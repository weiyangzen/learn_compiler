# Research: sources/bpf-next/drivers/message/fusion/Makefile

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/message/fusion/Makefile`
- Purpose: object composition for Fusion MPT drivers.
- Key symbols/deps/integration: SPI/FC/SAS each share `mptbase.o` and `mptscsih.o` with a transport-specific object; `mptctl.o` and `mptlan.o` are optional extras; commented `ccflags-y` notes how verbose logging is enabled when `CONFIG_FUSION_LOGGING` is set.
- Risks/study notes: this file is the shortest map of which modules share common core code versus transport-specific frontends.
