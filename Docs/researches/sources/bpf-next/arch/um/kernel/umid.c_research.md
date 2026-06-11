# Research: sources/bpf-next/arch/um/kernel/umid.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/umid.c`
Purpose: kernel-side parser for the `umid=` boot parameter. Important symbols: `set_umid_arg()`, `umid_inited`, `__uml_setup("umid=", ...)`. Dependencies: host-side `set_umid()` implementation in `os-Linux/umid.c` and early setup registration. Integration role: feeds a unique machine ID into host-side pid/socket directory naming. Risks/study notes: parameter is only accepted once; duplicate `umid=` quietly warns and ignores later ones.
