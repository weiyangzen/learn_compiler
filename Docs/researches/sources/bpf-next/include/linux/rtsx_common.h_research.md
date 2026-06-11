# Research: sources/bpf-next/include/linux/rtsx_common.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rtsx_common.h`
Purpose: tiny common header for Realtek card-reader drivers. Important symbols: driver-name strings, `RTSX_REG_PAIR`, SSC-depth/card-selection constants, and `struct rtsx_slot` with `card_event` callback.
Dependencies/integration: shared by PCI and possibly platform/card-function pieces. Risks/study notes: mostly naming/constants; `struct rtsx_slot` suggests multiple child functions hang off a shared controller.
