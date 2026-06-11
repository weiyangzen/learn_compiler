# Research: sources/bpf-next/arch/alpha/kernel/pc873xx.h

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/pc873xx.h`
Purpose: register and model constants plus function declarations for PC873xx support.
Important symbols: `REG_*` control-register offsets, `PC87303`..`PC87334` model IDs, probe/config API declarations.
Dependencies/integration: paired directly with `pc873xx.c`.
Risks/study notes: `PC87312` is defined but not identified in the visible probe logic, which is worth checking elsewhere if support is expected.
