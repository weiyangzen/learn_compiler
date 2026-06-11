# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-setup.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-setup.c`
- Purpose: top-level IP22 platform setup sequence.
- Key symbols: `plat_mem_setup()`.
- Dependencies/integration: assigns `board_be_init = ip22_be_init`, initializes HPC and MC, optionally enables board cache, maps the EISA I/O port window, and chooses serial vs ARC console based on ARCS environment variables.
- Risks/study notes: this is the ordering hub for IP22 boot, so its call sequence is important. Console selection depends on firmware strings and may route to ARC even when graphics is absent.
