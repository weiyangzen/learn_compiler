# Research: sources/bpf-next/arch/hexagon/include/asm/uaccess.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/uaccess.h`
Purpose: user-memory access declarations. Key items: declares `raw_copy_from_user`, `raw_copy_to_user`, advertises inline-copy capability macros, defines `__clear_user` to `__clear_user_hexagon`, then includes generic uaccess helpers. Dependencies/integration: implementations are in `mm/copy_*` and `mm/uaccess.c`. Risks/study: correctness depends on exception-table fixups in the assembly copy routines.
