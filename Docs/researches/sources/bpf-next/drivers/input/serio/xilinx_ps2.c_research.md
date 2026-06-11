# Research: sources/bpf-next/drivers/input/serio/xilinx_ps2.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/serio/xilinx_ps2.c`
- Purpose: Device Tree platform driver exposing Xilinx XPS PS/2 hardware as a serio port.
- Important symbols/config: MMIO offsets and interrupt masks for the XPS2 block; `struct xps2data` stores IRQ, lock, remapped registers, sticky `flags`, serio pointer, and device pointer; `sxps2_write/open/close` provide serio callbacks.
- Dependencies/integration: matched by OF compatible `xlnx,xps-ps2-1.00.a`; uses OF address/IRQ parsing, `request_mem_region`, `ioremap`, big-endian MMIO helpers, and serio registration.
- Risks/study notes: error state is accumulated in `drvdata->flags` until a receive completes; probe/remove use explicit resource management and leak risk would come from missed failure edges; write path returns `-EAGAIN` if TX is full rather than blocking/retrying.
