# Research: sources/bpf-next/include/linux/platform_data/asoc-imx-ssi.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/asoc-imx-ssi.h`
i.MX SSI platform-data header for ASoC. It exposes FIQ-related extern symbols, `imx_ssi_platform_data` with flag bits (`DMA`, `AC97`, `NET`, `SYN`, `I2S_SLAVE`) plus AC97 reset callbacks, and `mxc_set_irq_fiq()`. Integration role is board/SoC glue; study risk is that flags combine transport mode and protocol behavior in one bitfield, so incompatible combinations are possible unless validated elsewhere.
