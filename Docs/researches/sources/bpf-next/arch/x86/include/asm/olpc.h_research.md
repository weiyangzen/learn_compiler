# Research: sources/bpf-next/arch/x86/include/asm/olpc.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/olpc.h`
- Purpose: OLPC platform identification and GPIO/PM declarations.
- Key symbols/config: `struct olpc_platform_t`, flags `OLPC_F_PRESENT` / `OLPC_F_DCON`, helpers `olpc_board()`, `olpc_board_pre()`, `machine_is_olpc()`, `olpc_has_dcon()`, `olpc_board_at_least()`, GPIO assignments, PM hooks under `CONFIG_OLPC_XO1_PM`.
- Dependencies/integration: board-detection, DCON support, XO1 PM, and PCI init.
- Risks: board revision encoding is specialized and documented in comments; feature checks compile to stubs when OLPC support is off.
- Study notes: mostly platform-ID glue plus constant definitions.
