# Research: sources/bpf-next/drivers/mmc/host/sdhci-dove.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-dove.c`
- Purpose: Minimal SDHCI platform driver for Marvell Dove with a couple of register quirks.
- Important symbols/configuration: `sdhci_dove_readw()` fakes absent `SDHCI_HOST_VERSION`/`SDHCI_SLOT_INT_STATUS` as zero; `sdhci_dove_readl()` masks out `SDHCI_CAN_VDD_300`. Quirks disable simultaneous VDD/power handling, busy IRQ, correct timeout behavior, and high-speed bit reliance.
- Dependencies: SDHCI platform layer, OF, clock framework.
- Integration role: Thin compatibility shim around a nearly standard controller. Probe just initializes the platform host, enables the clock, parses DT, and adds the host.
- Risks: Very little policy here, so correctness leans on the quirk mask being complete. The probe path does not check `devm_clk_get_enabled()` for `IS_ERR()`, so failure propagation is weaker than many newer drivers.
- Study notes: Best read as a compact example of an SDHCI shim with custom read accessors rather than deep controller logic.
