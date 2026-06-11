# Research: sources/bpf-next/drivers/mmc/host/sdhci_f_sdh30.c

Source group: `group-002326-0d0d3f69ac2e`
Grouped report: `Docs/researches/groups/group-002326-0d0d3f69ac2e_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci_f_sdh30.c`
- Purpose: Fujitsu/Socionext platform wrapper around generic SDHCI for the F_SDH30 controller, adding vendor register initialization, software voltage switch sequencing, reset customization, optional command/data delay enable, and platform clock/reset management.
- Important symbols: private state `struct f_sdhost_priv`; `sdhci_f_sdh30_soft_voltage_switch()` toggles vendor IO-control bits and optionally enables HS200 vendor mode; `sdhci_f_sdh30_reset()` ensures clock presence before reset, re-applies vendor delay settings, and can force card insertion for nonremovable media.
- Configuration: `sdhci_f_sdh30_pltfm_data` sets `SDHCI_QUIRK_NO_ENDATTR_IN_NOPDESC`, `SDHCI_QUIRK_INVERTED_WRITE_PROTECT`, `SDHCI_QUIRK2_SUPPORT_SINGLE`, and `SDHCI_QUIRK2_TUNING_WORK_AROUND`. DT property `fujitsu,cmd-dat-delay-select` toggles vendor delay programming.
- Dependencies: `sdhci-pltfm`, core SDHCI helpers (`sdhci_set_clock`, `sdhci_set_bus_width`, `sdhci_set_uhs_signaling`), OF/ACPI matching, clocks, reset controller, and the vendor register definitions in `sdhci_f_sdh30.h`.
- Integration role: thin platform driver that mostly delegates to SDHCI core but injects vendor-specific prep before `sdhci_add_host()` and during reset/voltage switch.
- Risks: reset path mutates controller clock and vendor registers in a specific order; if the controller reports no timeout clock, the driver forces `SDHCI_QUIRK_DATA_TIMEOUT_USES_SDCLK`, which materially changes timeout calculations in the core. Probe error paths rely on partial cleanup ordering for clocks/reset.
- Study notes: the file is small because most behavior lives in `sdhci.c`; the useful parts to trace are vendor register side effects during probe, reset, and voltage switching.
