# Research: sources/bpf-next/drivers/mmc/host/sdhci-pci-o2micro.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-o2micro.c`
- Purpose: BayHub/O2Micro PCI SDHCI glue with heavy vendor-register setup, custom tuning, DLL recovery, MSI enablement, and SD Express handling for multiple device IDs.
- Important symbols/configuration: `struct o2_host` tracks `dll_adjust_count`; `sdhci_o2_execute_tuning()` implements hardware tuning plus DLL-shift recovery via `sdhci_o2_dll_recovery()` and temporarily downgrades 8-bit tuning to 4-bit; `sdhci_pci_o2_set_clock()` rewrites PLL/base-clock settings and DLL source selection; `sdhci_pci_o2_probe()`/`probe_slot()` contain per-device register recipes and capability quirks.
- Dependencies/integration: built on SDHCI PCI core types from `sdhci-pci.h`; uses PCI config space, SDHCI core, MMC ops overrides (`execute_tuning`, `get_cd`, `init_sd_express`), and exports `const struct sdhci_pci_fixes sdhci_o2`.
- Risks: many vendor writes require WP unlock/lock sequencing, making failure paths sensitive; DLL lock detection semantics are non-obvious and even polled for unstable toggling; per-device branches materially change capabilities and signaling assumptions.
- Study notes: separate “global probe-time PCI programming” from “per-request/per-clock runtime behavior”; the `dmdn_table` and PLL-related constants are central to understanding the recovery path.
