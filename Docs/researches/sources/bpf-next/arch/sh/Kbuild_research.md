# Research: sources/bpf-next/arch/sh/Kbuild

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/Kbuild`
Top-level SH subdir composition. It always builds `kernel/ mm/ boards/`, conditionally adds `math-emu/` and `cchips/hd6446x/`, and marks `boot` for cleaning. Integration role is simply arch subtree object selection.
