# Research: sources/bpf-next/arch/arm/mach-s3c/sleep-s3c64xx.S

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/sleep-s3c64xx.S`
- Purpose: low-level resume entry image for S3C64XX suspend, beginning with magic word `0x2bedf00d` and exporting `s3c_cpu_resume`.
- Dependencies/integration: consumed by bootloader/resume handoff through `INFORM0`; includes `map.h` and overrides `S3C64XX_VA_GPIO` for MMU-off context. Risk: this path assumes caches/MMU are off and branches directly into generic `cpu_resume`.
