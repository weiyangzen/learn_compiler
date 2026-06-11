# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic_bytcrc.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_bytcrc.c`
Purpose: Backend for Bay Trail Crystal Cove PMIC opregions, including power, thermal, and policy support.

Important symbols/configuration:
- `PWR_SOURCE_SELECT` is required for power enable semantics.
- `PMIC_A0LOCK_REG` must be unlocked before writing thermal policy enable.
- `power_table[]` and `thermal_table[]` cover a subset of documented rails/sensors; several entries are intentionally missing/commented.

Dependencies/integration:
- Builtin platform driver `byt_crystal_cove_pmic`.
- Uses shared Intel core and exports generic MIPI sequence support through `pmic_i2c_address = 0x6e`.

Risks:
- Some regulators are omitted due to unknown register mappings; AML accesses to those addresses cannot be supported here.
- Power `bit = 0x00` is meaningful because callbacks combine `PWR_SOURCE_SELECT` with `BIT(bit)`; this makes semantics less obvious than mask-based backends.
- Policy updates temporarily modify lock register state and must restore it correctly.

Study notes:
- Raw temperature is 10-bit, split across a register and `reg-1` low bits.
- Generic MIPI PMIC sequence execution falls back to plain `regmap_update_bits()` when I2C address matches the backend’s PMIC address.
