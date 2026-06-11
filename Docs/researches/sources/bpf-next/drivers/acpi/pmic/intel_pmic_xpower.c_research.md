# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic_xpower.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_xpower.c`
Purpose: Backend for XPower AXP288 PMIC opregions, covering power, thermal, GPIO opregion stub, and PMIC-sequence support.

Important symbols/configuration:
- `power_table[]` includes regular rails and special GPIO1-LDO handling via register `0x92`.
- Thermal readings all source from GPADC, with TS-current-source handling around reads.
- `intel_xpower_lpat_raw_to_temp()` clamps raw values to LPAT bounds to tolerate broken firmware tables.
- Installs an additional GPIO address space handler that simply returns `AE_OK`.

Dependencies/integration:
- Depends on `MFD_AXP20X_I2C` and IOSF MBI locking helpers to serialize PUNIT I2C access.
- Builtin platform driver `axp288_pmic_acpi`.
- Uses shared Intel core plus direct ACPI GPIO handler installation.

Risks:
- Correctness depends on carefully switching/restoring TS current source around GPADC reads.
- Several operations require IOSF MBI blocking; failure prevents register access.
- GPIO opregion handler is a stub, so AML expecting functional GPIO semantics is not implemented here.

Study notes:
- GPI1 regulator is not simple bit enable; it uses a 3-bit mode field with explicit ON/OFF encodings.
- PMIC sequence helper only accepts I2C address `0x34`.
