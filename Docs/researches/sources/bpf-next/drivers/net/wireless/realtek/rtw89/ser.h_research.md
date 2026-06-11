# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/ser.h

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ser.h`
- Purpose: public SER interface.
- Important symbols: `rtw89_ser_init()`, `rtw89_ser_deinit()`, `rtw89_ser_notify()`, `rtw89_ser_recfg_done()`.
- Dependencies: only `core.h` at the interface level; implementation details stay in `ser.c`.
- Integration role: lets the rest of `rtw89` initialize recovery, forward hardware error notifications, and signal completion of L2 reconfiguration.
- Study notes: the header intentionally exposes only lifecycle and notification entry points, not the internal state machine.
