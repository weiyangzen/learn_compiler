# Research: sources/bpf-next/drivers/parport/parport_sunbpp.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_sunbpp.c`
- Purpose: SPARC SBUS/SBUS-OF driver for the Sun bidirectional parallel port (`SUNW,bpp`), mapping native BPP/DMA/handshake registers into PC-style parport operations.
- Important symbols/config: `status_sunbpp_to_pc()` and `control_sunbpp_to_pc()` translate SBUS register bits to `PARPORT_STATUS_*` and `PARPORT_CONTROL_*`; `parport_sunbpp_frob_control()` writes `p_tcr` and `p_or` to emulate PC control semantics. `bpp_probe()` ioremaps the OF resource, clones the ops table, registers the port, and requests the shared IRQ.
- Dependencies/integration: uses Open Firmware / platform-device discovery, SBUS accessors (`sbus_readb/writel`), Sun BPP register definitions from `<asm/sunbpp.h>`, and the generic parport/IRQ APIs.
- Risks/study notes: despite comments about DMA hardware, the visible driver registers the port with `PARPORT_DMA_NONE` and only toggles the DMA interrupt-enable bit. Resource ownership is manual: mapped MMIO, cloned ops, IRQ, and parport all unwind in `bpp_remove()`.
