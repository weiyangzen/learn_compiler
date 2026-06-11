# Research: sources/bpf-next/arch/arm/mach-s3c/sdhci.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/sdhci.h`
- Purpose: SDHCI platform-data API for Samsung boards; declares copy helpers, per-controller set functions, default platdata objects, GPIO setup hooks, and default-assignment helpers for S3C64XX.
- Dependencies/integration: board files call the set functions, CPU init code seeds `cfg_gpio`, and drivers consume the resulting device names/caps. Risks: helpers are config-gated and no-op when support is absent; `s3c_sdhci_setname()` mutates global platform-device names by integer ID.
