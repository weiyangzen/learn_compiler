# Research: sources/bpf-next/arch/x86/lib/inat.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/inat.c`
Thin API layer over generated instruction-attribute tables from `inat-tables.c`. Functions such as `inat_get_opcode_attribute()`, `inat_get_escape_attribute()`, `inat_get_group_attribute()`, `inat_get_avx_attribute()`, and `inat_get_xop_attribute()` abstract primary/escape/group/VEX/XOP table lookups. Integration role is foundational for `insn.c` and `insn-eval.c`. Study note: this file is simple, but its correctness depends entirely on the generated table layout and the prefix/group lookup rules.
