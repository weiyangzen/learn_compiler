# Research: sources/bpf-next/arch/xtensa/kernel/Makefile

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/Makefile`
Purpose: kernel-object list and linker-script postprocessing rules. Key details: conditional objects by config; custom `sed-y` rewrites `vmlinux.lds` so Xtensa `.literal` sections are grouped with `.text` to satisfy `L32R` reach limits. Integration role: build correctness for arch image layout. Risks/study notes: the linker-script rewrite is architecture-specific and easy to break with section-name changes.
