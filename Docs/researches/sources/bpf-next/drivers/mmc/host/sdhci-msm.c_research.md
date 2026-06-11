# Research: sources/bpf-next/drivers/mmc/host/sdhci-msm.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-msm.c`
- Purpose: large Qualcomm SDHCI driver supporting multiple controller generations, DLL/tuning/calibration flows, power IRQ mediated regulator switching, runtime PM, CQE, and optional ICE inline crypto.
- Important symbols/configuration: `struct sdhci_msm_host` is the central state holder for clocks, offsets, tuning/calibration state, power IRQ state, regulator state, CQE/ICE flags. Variant abstraction is via `sdhci_msm_offset`, `sdhci_msm_variant_ops`, and `sdhci_msm_variant_info`, selected from `sdhci_msm_dt_match`. `sdhci_msm_ops` customizes clocking, UHS signaling, register writes, IRQ handling, timeout, and vendor dumps.
- Dependencies: SDHCI core, CQHCI (`sdhci-cqhci.h`, `cqhci.h`), OPP/interconnect, runtime PM, regulators, pinctrl, resets, and Qualcomm ICE (`soc/qcom/ice.h`) behind `CONFIG_MMC_CRYPTO`.
- Integration role: probe resolves variant data from DT, resets the controller, brings up clocks/OPP votes, maps legacy `core_mem` when needed, enables power IRQ handling, installs tuning/voltage-switch hooks, optionally adds CQE host support, and enables runtime PM autosuspend. Resume restores clocks and optionally DLL state.
- Risks: driver behavior is heavily stateful and timing-sensitive. Power sequencing depends on threaded power IRQ acknowledgement and current-state tracking (`curr_pwr_state`, `curr_io_level`); mismatches can deadlock waits or mis-sequence regulators. DLL/tuning paths have many SoC-version branches and magic register values, so regression risk is high when adding variants. Error paths mostly disable clocks, but probe has many mid-flight steps to audit when changing resource ownership. `sdhci_msm_runtime_resume()` can return after enabling clocks without unwinding if SDR DLL restore fails.
- Study notes: key internal flows are `sdhci_msm_execute_tuning()` for SDR/HS200 phase search, `sdhci_msm_hs400_dll_calibration()` for HS400, `__sdhci_msm_check_write()` plus `sdhci_msm_check_power_status()` for write-triggered PMIC coordination, and `sdhci_msm_cqe_add_host()` for CQE setup. Crypto support splits into CQE keyslot plumbing plus non-CQE per-request ICE register programming.
