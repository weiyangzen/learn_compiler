# Research: sources/bpf-next/drivers/mmc/host/sdhci-cqhci.h

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-cqhci.h`
- Purpose: Tiny shared helper for drivers that combine SDHCI and CQHCI without forcing a hard module dependency boundary.
- Important symbols/configuration: `sdhci_and_cqhci_reset()` deactivates CQE via `cqhci_deactivate()` before issuing `sdhci_reset()` when `MMC_CAP2_CQE` is enabled and `SDHCI_RESET_ALL` is requested.
- Dependencies: `cqhci.h` and `sdhci.h`.
- Integration role: Used by host drivers such as Broadcom STB and i.MX eSDHC to make full resets CQE-safe.
- Risks: Only covers full reset; command/data-only resets remain driver-specific.
- Study notes: This header exists to centralize a small but easy-to-miss reset ordering rule.
