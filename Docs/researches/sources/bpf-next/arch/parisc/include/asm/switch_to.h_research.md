# Research: sources/bpf-next/arch/parisc/include/asm/switch_to.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/switch_to.h`
Purpose: exposes task switch primitive.

Important symbols/configuration:
- `_switch_to(prev, next)` extern returns previous task pointer.
- `switch_to(prev, next, last)` wraps `_switch_to`.

Dependencies/integration:
- Used by scheduler/context-switch code.
- Implemented in assembly (`entry.S` contains `_switch_to`).

Risks/study notes:
- Very thin wrapper; correctness depends entirely on assembly implementation and register/save-area conventions.
