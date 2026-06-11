# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/Kconfig

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/Kconfig`
Declares the Sun6i ISP driver as a V4L platform/media-controller driver with DMA, PM, clk, regmap-mmio, and VB2 dependencies. The config makes clear this is a capture/ISP pipeline driver, not a codec. Minimal risk beyond build dependency correctness.
