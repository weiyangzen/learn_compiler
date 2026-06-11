# Research: sources/bpf-next/include/dt-bindings/soc/samsung,exynos-usi.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/soc/samsung,exynos-usi.h`
Samsung Exynos USI mode codes. Important symbols select UART/SPI/I2C multiplexing (`USI_MODE_*`) and provide deprecated aliases (`USI_V2_*`) for compatibility, showing active ABI migration without breaking old DTS. Study note: deprecated aliases should not be removed casually because DTS source may still reference them.
