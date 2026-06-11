# Research: sources/bpf-next/arch/mips/sibyte/common/Makefile

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sibyte/common/Makefile`
- Purpose: build manifest for SiByte common firmware/utility support.
- Key symbols/configuration: `cfe.o` always; `dma.o`, `bus_watcher.o`, `cfe_console.o`, `sb_tbprof.o` are config-gated.
- Dependencies/integration: groups firmware entry, optional SWIOTLB, optional bus-watcher diagnostics, and optional firmware-console support.
- Risks/study notes: none.
