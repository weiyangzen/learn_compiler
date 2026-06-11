# Research: sources/bpf-next/drivers/i2c/busses/i2c-ibm_iic.h

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ibm_iic.h`
- Purpose: shared register layout and bit definitions for the IBM IIC driver.
- Key symbols: `struct iic_regs` maps the 8/16-bit register block; `struct ibm_iic_private` stores adapter, MMIO pointer, waitqueue, IRQ, fast-mode flag, and clock divider; macros define controller status, control, mode, interrupt mask, transfer-count, reset, and direct-control bits.
- Integration role: this header is the hardware contract for `i2c-ibm_iic.c`; helpers like `DIRCTNL_FREE(v)` encode bus-free detection semantics used in reset and bit-bang quick transactions.
- Study notes: the split between `cntl/mdcntl/sts/extsts/xtcntlss/directcntl` is essential to reading the C file; note the driver directly uses `volatile struct iic_regs __iomem *`, so these offsets and widths are ABI-critical.
