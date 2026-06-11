# Research: sources/bpf-next/include/linux/mfd/rave-sp.h

Source group: `group-003779-47a9ac0cff72`
Grouped report: `Docs/researches/groups/group-003779-47a9ac0cff72_research.md`

## `sources/bpf-next/include/linux/mfd/rave-sp.h`
- Purpose: core definitions for the RAVE SP system processor MFD driver, including command IDs and event-notifier plumbing.
- Important symbols/configuration: `enum rave_sp_command` lists firmware/status/reset/I2C-status/control-events commands and the event base; `rave_sp_action_pack()` and unpack helpers encode an 8-bit event and 8-bit value into an `unsigned long`; `rave_sp_exec()` is the raw command path and `devm_rave_sp_register_event_notifier()` exposes event subscription.
- Dependencies/integration: depends on the notifier API; child drivers talk to the SP through the exec function and react to async events via notifier blocks.
- Risks/study notes: the header defines opcodes but not payload schemas, so wire-format interpretation lives elsewhere. The action packing assumes event/value remain 8-bit quantities; that is compact but easy to misuse if a caller passes wider data.
