# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/testmode.h

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/testmode.h`
- Purpose: packed wire-format definitions for MT7915 testmode MCU/RF-test commands and small enums used by `testmode.c`.
- Important symbols: `struct mt7915_tm_cmd`, its substructures (`trx`, `freq_offset`, `slot_time`, `clean_txq`), `struct mt7915_tm_rf_test`, `struct tm_tx_cont`, and enums for MAC TRX type, RF operation mode, and TAM arbiter mode.
- Dependencies: Linux packed layout and little-endian types; consumed directly by `mt76_mcu_send_msg()` calls, so binary layout matters.
- Integration role: header-level ABI between host driver and firmware test/ATE command handlers.
- Risks: packed unions make field alignment and size assumptions strict; any firmware/layout drift breaks command interpretation without compile-time detection.
- Study notes: compare each `param_idx` or RF function index in `testmode.c` with the matching payload struct here.
