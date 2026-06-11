# Research: sources/bpf-next/arch/arm/mach-s3c/setup-sdhci-gpio-s3c64xx.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/setup-sdhci-gpio-s3c64xx.c`
- Purpose: GPIO setup callbacks for HSMMC0/1/2; configures bus pins and, for internal card-detect modes, muxes/pulls CD lines.
- Dependencies/integration: these callbacks are wired into default platdata via `sdhci.h` helpers and consumed by SDHCI device setup. Risks: bus1 internal-CD handling uses `GPG(6)` with SFN3 rather than GPH, which is easy to misread; width argument directly changes pin-range size.
