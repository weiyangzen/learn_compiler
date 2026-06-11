# Research: sources/bpf-next/drivers/mmc/host/sdhci-pltfm.h

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pltfm.h`
- Purpose: public header for the platform helper layer, defining shared data structures, helper prototypes, and optional big-endian byte-swap accessors.
- Important symbols/configuration: `struct sdhci_pltfm_data`, `struct sdhci_pltfm_host`, `sdhci_pltfm_priv()`, and the `sdhci_be32bs_*` accessors which preserve transfer-mode/command write coupling through `xfer_mode_shadow`.
- Dependencies/integration: included by platform drivers like PIC32/PXA/ST/SPRD; exports PM ops and init/remove APIs from `sdhci-pltfm.c`.
- Risks/study notes: the big-endian accessors have non-trivial write semantics for `SDHCI_TRANSFER_MODE` and `SDHCI_COMMAND`; any driver using them must understand that writes are intentionally coalesced.
