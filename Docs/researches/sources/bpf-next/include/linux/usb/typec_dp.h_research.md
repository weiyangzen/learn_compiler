# Research: sources/bpf-next/include/linux/usb/typec_dp.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/typec_dp.h`
Purpose: DisplayPort Alt Mode constants and VDO bitfield helpers. Important symbols: SVID/mode IDs, DP state/pin-assignment enums, `typec_displayport_data`, macros parsing capabilities/status/configuration VDOs. Dependencies: `typec_altmode.h`, `bitfield.h`. Integration role: shared vocabulary for DP altmode drivers and mux implementations handling pin assignment and HPD/config notifications. Risks: deprecated assignments A/B/F remain defined for legacy use; receptacle-vs-plug interpretation changes pin assignment macros; bit macros assume raw VDO layout correctness. Study notes: `DP_CAP_PIN_ASSIGN_UFP_D/DFP_D` already normalize receptacle semantics, so prefer them over direct field extraction.
