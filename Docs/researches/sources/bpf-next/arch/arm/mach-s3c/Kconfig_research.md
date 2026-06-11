# Research: sources/bpf-next/arch/arm/mach-s3c/Kconfig

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/Kconfig`
Defines common Samsung/S3C64xx platform options, especially the split between legacy ATAGS support and DT-based boot, plus selectable built-in devices and PM/GPIO helpers. Important configuration risk: many source files in this subset are explicitly unused when booting via DT, so Kconfig combinations materially change code paths.
