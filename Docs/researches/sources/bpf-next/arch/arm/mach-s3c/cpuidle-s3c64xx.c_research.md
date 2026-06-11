# Research: sources/bpf-next/arch/arm/mach-s3c/cpuidle-s3c64xx.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/cpuidle-s3c64xx.c`
Registers a single cpuidle state that programs `S3C64XX_PWR_CFG` for WFI idle and then calls `cpu_do_idle()`, gated by `soc_is_s3c64xx()`. It is simple but tightly tied to the power register definition; no deeper residency/power-state framework is present here.
