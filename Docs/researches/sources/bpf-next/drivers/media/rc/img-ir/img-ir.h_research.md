# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir.h

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir.h`
- Shared private header for the ImgTec IR driver family: register offsets, bitfield macros, `struct img_ir_priv`, and MMIO access helpers.
- Important configuration surfaces are the control/status/IRQ/timing register definitions and the composition of `struct img_ir_priv` from raw and hardware subdrivers.
- Depends on Linux IO APIs and includes both `img-ir-raw.h` and `img-ir-hw.h`, making it the internal glue layer between the transport driver and the two decoding modes.
- Study note: nearly every behavioral detail in `img-ir-hw.c` maps directly to one of these register field macros.
