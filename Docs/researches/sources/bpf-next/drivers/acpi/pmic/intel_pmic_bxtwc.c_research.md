# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic_bxtwc.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_bxtwc.c`
Purpose: Backend for Intel BXT Whiskey Cove PMIC opregions, covering power rails and thermal/policy support.

Important symbols/configuration:
- Large `power_table[]` maps AML addresses to PMIC regulator control registers/bits.
- `thermal_table[]` maps thermal opregion offsets to ADC/alert registers.
- Backend ops implement regulator enable state, raw ADC-to-resistance conversion, auxiliary threshold programming, and thermal policy bits.

Dependencies/integration:
- Installed by builtin platform driver `bxt_whiskey_cove_pmic` on platform ID `bxt_wcove_region`.
- Uses generic Intel opregion core via `intel_pmic_install_opregion_handler()`.

Risks:
- Thermal conversion logic hardcodes `rlsb_array[]` and register packing rules; correctness is platform-specific.
- Power callback interprets some control values as masks with non-boolean meaning (`VR_MODE_*`), so generic “on/off” AML writes rely on backend-specific encoding.
- Documentation comments show address↔rail mapping but no runtime verification.

Study notes:
- LPAT conversion is enabled via `acpi_lpat_raw_to_temp`.
- Thermal table includes both temp channels and policy bits in the same address space, which the shared core distinguishes by address pattern.
