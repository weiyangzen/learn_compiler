# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtdc_ti.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtdc_ti.c`
Purpose: Backend for Cherry Trail Dollar Cove TI PMIC opregions, covering power and limited thermal reading.

Important symbols/configuration:
- Uses 10-bit BE-packed temperature registers (`PMIC_REG_MASK`, `be16_to_cpu`).
- `chtdc_ti_power_table[]` maps AML power addresses to LDO control registers.
- `chtdc_ti_thermal_table[]` maps a few sensor addresses to GPADC/BPTHERM/DIETEMP registers.

Dependencies/integration:
- Builtin platform driver `cht_dollar_cove_ti_pmic` with platform ID `chtdc_ti_region`.
- After successful opregion install, calls `acpi_dev_clear_dependencies()` on the parent to re-enumerate dependent devices.

Risks:
- No auxiliary temperature threshold or policy callbacks are implemented; thermal opregion coverage is read-only and partial.
- Register format assumptions are endian-sensitive and backend-specific.

Study notes:
- Power state is simply `BIT(0)` in each LDO register.
- Re-enumeration after install is important because AML dependencies may have blocked consumer devices until opregion support existed.
