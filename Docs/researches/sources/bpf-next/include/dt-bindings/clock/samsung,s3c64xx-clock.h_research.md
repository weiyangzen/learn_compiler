# Research: sources/bpf-next/include/dt-bindings/clock/samsung,s3c64xx-clock.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/samsung,s3c64xx-clock.h`
Samsung S3C64xx uses a single flat namespace for core clocks, HCLK/PCLK buses, special clocks, memory clocks, muxes, dividers, and `NR_CLKS`. The comment explicitly states these indices are ABI and new clocks must go in gaps or at the end, which is the most important maintenance rule visible in the file.
