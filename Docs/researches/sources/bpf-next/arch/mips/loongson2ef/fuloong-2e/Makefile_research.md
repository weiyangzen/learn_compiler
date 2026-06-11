# Research: sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/Makefile

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/Makefile`
Purpose: build manifest for the Fuloong-2E board subset. It always links `irq.o`, `reset.o`, and `dma.o`, so those files are the board-specific overrides layered atop common Loongson2EF code.
