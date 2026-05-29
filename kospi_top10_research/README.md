# KOSPI Top10 Trading Research System

삼성전자, SK하이닉스 등 KOSPI 시가총액 Top10 종목을 대상으로 하는 백테스트·모의투자 연구 시스템입니다.

## 범위

이 프로젝트의 1차 범위는 연구용 백테스트와 모의투자입니다. 실제 증권계좌 주문, 실제 브로커 API 연동, 계좌 토큰 저장 기능은 포함하지 않습니다.

## 주요 기능

- 날짜별 KOSPI Top10 universe 구성
- 상대거래량, 상대거래대금, 기관/외국인 수급, 신고가 돌파 feature 생성
- 다음 거래일 시가 기준 매수 시뮬레이션
- ATR 기반 익절/손절 백테스트
- 거래비용, 세금, 슬리피지 반영
- 모의투자 전용 paper broker
- 리스크 관리자
- 데이터 누수 방지 테스트

## 설치

```bash
pip install -r requirements.txt
```

## 실행

```bash
python main.py --mode backtest --config config/config.json
python main.py --mode paper_trading --config config/config.json
python main.py --mode daily_signal --config config/config.json
```

## 테스트

```bash
pytest -q
```

## 데이터 스키마

종목별 일봉:

```text
date, ticker, name, open, high, low, close, volume, trading_value, market_cap
```

수급 데이터:

```text
date, ticker, inst_net_buy_value, foreign_net_buy_value, individual_net_buy_value
```

시장 데이터:

```text
date, kospi_open, kospi_high, kospi_low, kospi_close, kospi_volume, kospi_trading_value
```

## 주의

- 현재 Top10을 과거 전체 기간에 고정하지 않습니다.
- 미래 데이터 누수를 금지합니다.
- 매수 체결은 신호일 다음 거래일 시가 기준입니다.
- 수익률 보장 문구를 사용하지 않습니다.
- 실제 주문 기능은 이 1차 구현에 포함하지 않습니다.
