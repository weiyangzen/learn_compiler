# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-hi3798mv200.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-hi3798mv200.c`
- Purpose: newer HiSilicon variant with DLL-assisted tuning, DT-provided phase map usage, and CRG regmap control.
- Important symbols/config: `struct dw_mci_hi3798mv200_priv`, `dw_mci_hi3798mv200_set_ios()`, DLL toggles via `dw_mci_hi3798mv200_enable_tuning()/disable_tuning()`, and `dw_mci_hi3798mv200_execute_tuning_mix_mode()` which treats `SDMMC_TUNING_FIND_EDGE` as failure and writes tuned phase back into `host->phase_map`.
- Dependencies: generic DW core, clock phase APIs, syscon/regmap phandle `"hisilicon,sap-dll-reg"`, DT phase map populated elsewhere.
- Integration role: similar to the CV200 driver but more integrated with common phase-map infrastructure and external CRG/DLL control.
- Risks: tuning mutates shared `host->phase_map` entries for multiple timing modes, so later mode switches depend on this side effect. DLL enable/disable failures abort tuning directly.
- Study notes: compare with `hi3798cv200`: same midpoint-window idea, but with DLL handshakes and host phase-map updates instead of only programming the sample clock immediately.
