# Research: sources/bpf-next/arch/mips/sgi-ip22/Makefile

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/Makefile`
- Purpose: build manifest for SGI IP22 platform support.
- Key symbols/configuration: always builds memory/HPC/interrupt/time/reset/setup/GIO/platform support; `ip22-berr.o`, `ip28-berr.o`, and `ip22-eisa.o` are configuration-gated by `CONFIG_SGI_IP22`, `CONFIG_SGI_IP28`, and `CONFIG_EISA`.
- Dependencies/integration: the split between `ip22-berr.o` and `ip28-berr.o` shows bus-error handling is board/revision-specific.
- Risks/study notes: EISA support is optional and isolated; IP22 and IP28 share much of the platform but not all fault handling.
