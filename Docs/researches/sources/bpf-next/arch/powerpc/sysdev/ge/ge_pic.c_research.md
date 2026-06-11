# Research: sources/bpf-next/arch/powerpc/sysdev/ge/ge_pic.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/ge/ge_pic.c`
- Purpose: chained interrupt-controller driver for a GE FPGA PIC exposing 32 interrupt lines behind a parent interrupt.
- Key symbols/config: register offsets (`GEF_PIC_INTR_STATUS`, `GEF_PIC_INTR_MASK`, `GEF_PIC_MCP_MASK`), `gef_pic_chip`, irq-domain ops (`gef_pic_host_map/xlate`), cascade handler `gef_pic_cascade()`, source selection in `gef_pic_get_irq()`.
- Dependencies/integration/risks: depends on OF mapping/IRQ parsing and generic irqdomain/chained-IRQ APIs; only CPU0 mask registers are used in mask/unmask paths, ack is effectively “mask only”, and init has little failure handling for `of_iomap()`/domain creation beyond early return.
