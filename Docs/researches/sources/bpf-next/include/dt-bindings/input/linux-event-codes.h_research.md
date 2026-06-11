# Research: sources/bpf-next/include/dt-bindings/input/linux-event-codes.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/input/linux-event-codes.h`
Purpose: DT-safe export of Linux input UAPI codes; symbols: exhaustive `EV_*`, `KEY_*`, `BTN_*`, `ABS_*`, `REL_*`, `SW_*`, LED/MSC/REP/SND constants and count macros; deps: none; role: canonical source for key/event numeric ABI in DT and C; risk/study note: header explicitly must contain only comments and defines because it is included from DTS.
