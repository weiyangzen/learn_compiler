# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.h

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.h`
Purpose: declarations for RTL8703B table objects exported from `rtw8703b_tables.c`.

Important symbols/configuration:
- Declares `rtw8703b_*_tbl` objects for BB PG, txpower limit, MAC, AGC, BB, and RF A tables.

Dependencies:
- Consumed by `rtw8703b.c`.

Integration role:
- Minimal interface allowing the chip descriptor to reference static tables.

Risks:
- None beyond keeping declarations synchronized with definitions.

Study notes:
- This is a manifest header only.
