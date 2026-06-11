# Research: sources/bpf-next/arch/arm/kernel/reboot.h

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/reboot.h`
- Purpose: local header declaring stack-switch helper and soft-restart entry used across reboot/stacktrace paths.
- Important symbols/config: `call_with_stack()`, `_soft_restart()`.
- Dependencies: bool type and external implementations elsewhere in arch code.
- Integration role: shared declaration point for reset and specialized stack execution helpers.
- Risks: minimal header, but callers must understand stack-switch constraints.
- Study notes: `call_with_stack()` is also special-cased by the frame-pointer unwinder.
