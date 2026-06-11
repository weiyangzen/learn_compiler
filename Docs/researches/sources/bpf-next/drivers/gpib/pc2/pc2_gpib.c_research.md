# Research: sources/bpf-next/drivers/gpib/pc2/pc2_gpib.c

Source group: `group-001307-5ca02c59bb3f`
Grouped report: `Docs/researches/groups/group-001307-5ca02c59bb3f_research.md`

## `sources/bpf-next/drivers/gpib/pc2/pc2_gpib.c`
- Purpose: ISA/PC-style GPIB driver for PC2, PC2a, PC2/IIa, and related boards, mostly as a board-specific wrapper around the shared `nec7210` library.
- Key symbols: `pc2_priv` embeds `nec7210_priv` plus IRQ and interrupt-clear I/O metadata; most interface methods (`pc2_read`, `pc2_write`, `pc2_command`, etc.) directly delegate to `nec7210_*`.
- Hardware-specific logic: `pc2_interrupt()` and `pc2a_interrupt()` are the main board-specific pieces; PC2a must manually clear an external interrupt circuit via `CLEAR_INTR_REG(irq)` after reading `ISR1/ISR2`.
- Dependencies and integration: depends on `nec7210.h` and `gpibP.h`; exports four `gpib_interface` instances (`pc2_interface`, `pc2a_interface`, `pc2a_cb7210_interface`, `pc2_2a_interface`) and registers all of them from module init.
- Configuration/resource handling: attachment distinguishes plain PC2 versus PC2a-style sparse I/O layouts, validates legal PC2a base addresses/IRQs, optionally provisions ISA DMA behind `PC2_DMA`, and always requests a pseudo IRQ for polling ATN changes.
- Risks/study notes: the file has many partial-setup error returns without visible unwind of earlier `request_region`, `request_irq`, DMA, or private allocation state; DMA support is explicitly half-disabled unless the driver is adapted to `isa_register_driver`; `line_status` is left `NULL` for all interfaces, so those boards rely on generic status/update paths only.
