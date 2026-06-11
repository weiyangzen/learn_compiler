# Research: sources/bpf-next/drivers/mmc/host/sdhci-brcmstb.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-brcmstb.c`
- Purpose: Broadcom STB SDHCI driver with SoC match tables, optional CQHCI integration, vendor register save/restore, custom reset behavior, and HS400 enhanced strobe support.
- Important symbols/configuration: `struct brcmstb_match_priv` defines per-compatible callbacks/flags/ops; `struct sdhci_brcmstb_priv` stores mapped config/boot regs, clock-gating state, and CQE flags. Variant-specific ops include `brcmstb_reset_74165b0()`, `sdhci_brcmstb_set_clock()`, `sdhci_brcmstb_set_uhs_signaling()`, and `sdhci_brcmstb_hs400es()`. CQE setup is routed through `sdhci_brcmstb_add_host()` and `sdhci_brcmstb_cqhci_irq()`.
- Dependencies: SDHCI platform layer, Broadcom nonstandard CFG/BOOT MMIO windows, CQHCI, clock framework, OF matching, and the helper header `sdhci-cqhci.h`.
- Integration role: Provides SoC-specific policy/errata handling around a mostly SDHCI-compatible controller. Probe selects variant behavior from OF data, maps auxiliary register blocks, adjusts capabilities from DT/clock properties, and conditionally enables CQE.
- Risks: Variant behavior is highly data-driven and mutates shared ops structures in probe (`match_priv->ops->irq = ...` when CQE is enabled), which is subtle. Suspend/resume depends on saving/restoring nonstandard config registers for some chips. Clock-base override via DT disables presets because preset values become wrong afterward.
- Study notes: Read `match_priv_*` definitions first; they are effectively the driver’s feature matrix. CQE support is additive rather than universal, and reset paths explicitly re-enable clock gating because reset clears it.
