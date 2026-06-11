# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_device.h

Source group: `group-003354-ca9ac30ef829`
Grouped report: `Docs/researches/groups/group-003354-ca9ac30ef829_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_device.h`
- Purpose: declares the MaxCmdSN helpers.
- Important symbols: `iscsit_determine_maxcmdsn()`, `iscsit_increment_maxcmdsn()`.
- Dependencies: opaque session/command structs.
- Integration role: simple cross-file interface for command-window logic.
- Risks: none beyond caller misuse of the exported semantics.
- Study notes: pair with login/session management code to see when the window is initialized vs advanced.
