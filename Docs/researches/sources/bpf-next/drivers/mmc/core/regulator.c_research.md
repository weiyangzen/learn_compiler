# Research: sources/bpf-next/drivers/mmc/core/regulator.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/regulator.c`
- Purpose: regulator helpers for VMMC/VQMMC/VQMMC2, OCR mask derivation, signal-voltage switching, and undervoltage event handling.
- Important symbols/configuration: under `CONFIG_REGULATOR`, `mmc_regulator_get_ocrmask()` derives supported OCR bits from regulator voltages; `mmc_regulator_set_ocr()` powers VMMC to the selected OCR bit; `mmc_regulator_set_vqmmc()` and `mmc_regulator_set_vqmmc2()` perform signal-voltage transitions; `mmc_regulator_get_supply()` acquires optional regulators; `mmc_regulator_register_undervoltage_notifier()` wires regulator events to `uv_work`, whose worker calls `mmc_handle_undervoltage(host)`.
- Dependencies: regulator framework, MMC host `ios` state, workqueues, notifier API, core voltage helpers such as `mmc_vddrange_to_ocrmask()`.
- Integration role: shared power-supply glue for host drivers and graceful undervoltage shutdown support used by the MMC core.
- Risks: optional regulators are represented by `ERR_PTR` and callers must distinguish “absent” from “probe defer”; `mmc_regulator_set_voltage_if_supported()` may return positive `1` to mean “already set”; undervoltage handling sets `host->undervoltage` and queues one high-priority worker, so reset/clear semantics must happen elsewhere.
- Study notes: the two main paths are “probe-time supply discovery” and “runtime voltage change / undervoltage notification”.
