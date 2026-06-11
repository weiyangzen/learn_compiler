# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7710.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/clock-sh7710.c`
- SH7710/SH7720-era clock backend using a single `md_table[]` for all master/module/bus/CPU scaling decisions. Bit slices are simple: low 3 bits for module/master, upper nibbles for bus/CPU.
- This is the simplest SH3 clock parser in the set. Risk is implicit table size trust: extracted values beyond the 7-element initialized range would index garbage, though hardware likely prevents this.
