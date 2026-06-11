# Research: sources/bpf-next/arch/parisc/mm/Makefile

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/mm/Makefile`
- Purpose: build manifest for `arch/parisc/mm`.
- Key symbols/deps: always builds `init.o fault.o ioremap.o fixmap.o`; conditionally adds `hugetlbpage.o` under `CONFIG_HUGETLB_PAGE`.
- Integration/risks/study notes: this is the only visible build/config source in the MM subset; it shows `fault.c` and `fixmap.c` are always part of parisc MM, while hugepage support is optional.
