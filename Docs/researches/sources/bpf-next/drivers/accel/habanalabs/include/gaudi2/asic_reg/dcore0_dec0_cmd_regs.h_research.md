# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_dec0_cmd_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_dec0_cmd_regs.h`
Register offsets for the `DCORE0_DEC0_CMD` `VSI_CMD` block. It gives addresses for `SWREG0` through `SWREG26` and scratch `SWREG64-67`. Dependency is direct on `dcore0_dec0_cmd_masks.h` for the meaning of each software register. Integration role is the address layer of the decoder command interface. Study note: the sparse jump from `SWREG26` to `SWREG64` suggests reserved or omitted windows in the underlying IP; consumers should not assume contiguous semantic numbering.
