# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-ma35d1.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-ma35d1.c`
Purpose: Nuvoton MA35D1 SDHCI platform driver with command-conflict control, 128MB ADMA boundary handling, pinctrl-based voltage switching, and reset-before-tuning restore logic.

Important symbols/configuration:
- `struct ma35_priv` holds reset control and optional pinctrl states for default vs UHS signaling.
- `restore_data[]` enumerates SDHCI/vendor registers that must survive the reset required before tuning.
- `ma35_adma_write_desc()` mirrors the common 128MB-split workaround used by other drivers.
- `ma35_set_clock()` toggles `MA35_SDHCI_CMD_CONFLICT_CHK` based on whether clock exceeds `MMC_HIGH_52_MAX_DTR`.
- `ma35_execute_tuning()` snapshots selected registers, hard-resets the block, restores the snapshot, then delegates to generic `sdhci_execute_tuning()`.

Dependencies/integration:
- Uses `sdhci-pltfm`, clock/reset/pinctrl/regmap APIs, and optional `"nuvoton,sys"` syscon phandle to assert voltage stability for 1.8V.
- Probe sets host callbacks for voltage switching and tuning, then configures DMA burst chunking in `MA35_SDHCI_MBIUCTL` after `sdhci_add_host()`.

Risks:
- Tuning restore depends entirely on `restore_data[]`; omitted state would be silently lost across the forced reset.
- Pinctrl transitions are optional and error-tolerant, so board pin states must be correct in DT or voltage switching may only be partially implemented.
- Post-add-host MBIU programming means runtime behavior changes after registration; failures before that point leave the host in a different state.

Study notes:
- This file is straightforward: one shared platform driver with three nonstandard behaviors: conflict-check switching, ADMA split, and reset-backed tuning.
- The explicit register-restore table is the most important implementation detail.
