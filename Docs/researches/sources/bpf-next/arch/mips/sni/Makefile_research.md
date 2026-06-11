# Research: sources/bpf-next/arch/mips/sni/Makefile

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/Makefile`
- Purpose/integration: collects SNI platform support files for IRQ, reset, setup, several board families, and time; `eisa.o` is conditional on `CONFIG_EISA`.
- Key symbols/deps: shows board-family split across `a20r`, `rm200`, `pcimt`, and `pcit`.
- Study notes: use this to locate which translation units matter for a given SNI board type.
