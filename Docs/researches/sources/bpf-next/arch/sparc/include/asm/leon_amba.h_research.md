# Research: sources/bpf-next/arch/sparc/include/asm/leon_amba.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/leon_amba.h`
- Purpose: LEON AMBA Plug-and-Play register maps, device IDs, and software structures for bus scanning and device discovery.
- Key symbols/config: UART/timer/PS2/IRQMP register bits, register-map structs for IRQ controller/UART/GPTIMER, AMBA bus tables, APB/AHB device descriptors, global LEON bus/timer/IRQ state, and large vendor/device ID tables.
- Dependencies/integration: boot-time LEON device-tree probing and on-chip peripheral drivers use these definitions heavily.
- Risks/study notes: maxima like `AMBA_MAXAPB_DEVS` and fixed table sizes are hard-coded; the header is effectively the board-discovery schema for LEON SoCs.
