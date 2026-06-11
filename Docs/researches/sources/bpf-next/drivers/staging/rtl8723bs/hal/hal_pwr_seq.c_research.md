# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_pwr_seq.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_pwr_seq.c`
Defines static `wlan_pwr_cfg` arrays for every RTL8723B power transition: power-on, radio-off, card disable/enable, suspend/resume, hardware power-down, and firmware/software LPS enter/leave. The arrays are built entirely from macros like `RTL8723B_TRANS_CARDEMU_TO_ACT` and `RTL8723B_TRANS_END`. Dependency is `hal_pwr_seq.h`, which must provide the transition macros and `struct wlan_pwr_cfg`. Integration role: declarative power-sequencing data consumed by the lower-level power parser. Study note: no logic lives here; correctness depends entirely on the macro expansions and array sizing constants.
