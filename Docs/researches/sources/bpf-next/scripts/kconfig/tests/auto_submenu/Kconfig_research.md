# Research: sources/bpf-next/scripts/kconfig/tests/auto_submenu/Kconfig

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/auto_submenu/Kconfig`
Purpose: test fixture for automatic submenu creation from consecutive dependency chains. Key configuration: `A -> A0 -> A0_0`, `A1` plus a dependent `choice`, independent `B`, and later dependent `C` that should not be grouped because it is non-consecutive. Dependencies: relies on submenu creation in `menu.c::_menu_finalize()`. Integration role: declarative input verifying tree restructuring and indentation rules. Risks/study notes: comments document expected hierarchy precisely; useful for understanding the consecutive-item requirement.
