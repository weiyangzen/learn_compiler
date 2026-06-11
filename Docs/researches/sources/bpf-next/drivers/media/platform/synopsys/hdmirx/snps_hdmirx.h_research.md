# Research: sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx.h

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/synopsys/hdmirx/snps_hdmirx.h`
Central register/bitfield map for the Synopsys HDMI RX block and adjacent RK3588 GRF glue. It is effectively the hardware ABI for `snps_hdmirx.c` and `snps_hdmirx_cec.c`, defining controller, PHY, DMA, interrupt, EDID, SCDC, and CEC register offsets plus packing macros like `UPDATE()`/`HIWORD_UPDATE()`. Study note: this file is the quickest way to understand subsystem boundaries and interrupt domains; there is also a duplicated `OPMODE_STS_MASK` define, which is harmless if identical but is maintenance noise.
