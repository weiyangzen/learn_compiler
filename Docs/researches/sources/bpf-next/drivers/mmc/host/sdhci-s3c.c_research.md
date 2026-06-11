# Research: sources/bpf-next/drivers/mmc/host/sdhci-s3c.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-s3c.c`
- Purpose: Samsung S3C/Exynos SDHCI glue handling multi-source bus clocks, SoC-specific control registers, runtime PM, and DT/platform-data card-detect policy.
- Important symbols/configuration: `struct sdhci_s3c` stores multiple bus clocks and current source; `sdhci_s3c_set_clock()` chooses the best clock source/divider and reprograms Samsung-specific control registers; `sdhci_cmu_*` variants handle non-standard divider hardware; `sdhci_s3c_parse_dt()` derives `cd_type` and `max_width`; driver data selects `no_divider` and ops for Exynos4.
- Dependencies/integration: uses plain `sdhci_alloc_host()` rather than `sdhci-pltfm`; integrates with platform data `mmc-sdhci-s3c.h`, OF matches, runtime PM, and MMC OF parsing.
- Risks: clock selection logic spans multiple external clock providers and Samsung-private registers, so mismatched DT clock topology can break timing; card-detect and power-management behavior diverge depending on `cd_type`; some assignments use `host->mmc->caps = MMC_CAP_NONREMOVABLE` instead of OR-ing, which is worth checking in context.
- Study notes: understand the two clock models separately: classic divided sources versus CMU-managed “no divider” variants.
