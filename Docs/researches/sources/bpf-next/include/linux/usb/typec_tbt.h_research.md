# Research: sources/bpf-next/include/linux/usb/typec_tbt.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/typec_tbt.h`
Purpose: Thunderbolt 3/Intel Type-C altmode constants and VDO helpers. Important symbols: Intel/TBT SVIDs, `TYPEC_TBT_MODE`, `typec_thunderbolt_data`, device/cable/enter-mode bitfield macros. Dependencies: `typec_altmode.h`, `bitfield.h`. Integration role: shared spec encoding for TBT mode discovery and entry logic. Risks: packed meanings such as cable speed/rounded support/link training are bit-precise; misuse can break enter-mode negotiation. Study notes: `TYPEC_TBT_MODE` reuses `TYPEC_STATE_MODAL`; `TBT_ENTER_MODE_*` macros build enter VDO content from cable properties.
