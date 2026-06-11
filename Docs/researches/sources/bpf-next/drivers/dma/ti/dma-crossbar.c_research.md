# Research: sources/bpf-next/drivers/dma/ti/dma-crossbar.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/dma-crossbar.c`
Implements TI DMA crossbar routing for AM335x/AM437x and DRA7xx families using the DMA router framework. It has two distinct backends: `ti_am335x_xbar_*` writes direct event mux bytes to fixed DMA lines, while `ti_dra7_xbar_*` dynamically allocates free crossbar outputs with bitmap tracking and optional reserved ranges. Dependencies include OF DMA router APIs, platform resources, DMA master phandles, and lightweight synchronization (`mutex` only on DRA7). Integration role: rewrites client DMA specs so downstream EDMA/sDMA controllers see a routable request line, and cleans mappings up on route release. Risks/study points: AM335x special-cases events 60-63 due to reversed byte layout, DRA7 routing mutates `dma_spec->args[0]` in place and depends on correct `dma-masters` compatibility matching, and there is no remove path because it is registered via `arch_initcall`.
