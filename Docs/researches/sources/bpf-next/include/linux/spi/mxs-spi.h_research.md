# Research: sources/bpf-next/include/linux/spi/mxs-spi.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/mxs-spi.h`
Low-level register definitions and small runtime context for Freescale i.MX23/i.MX28 SSP-based SPI/MMC hardware. It defines a large set of register offsets/bitfields, the `mxs_ssp` context (MMIO base, clock, DMA channel, PIO words, SoC variant), and `mxs_ssp_set_clk_rate()`. Integration role is controller-driver internal hardware programming support. Study note: many register offsets depend on `ssp_is_old(host)`, so the `devid` field is semantically critical and mistakes will target the wrong address layout.
