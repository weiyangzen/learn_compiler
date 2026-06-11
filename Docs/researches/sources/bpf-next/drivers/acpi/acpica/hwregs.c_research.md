# Research: sources/bpf-next/drivers/acpi/acpica/hwregs.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwregs.c`
- Purpose: generic ACPI register read/write layer for GAS-described control/status blocks plus PM1/PM2/timer/SMI helper routines.
- Important symbols/config: `acpi_hw_get_access_bit_width` distinguishes FADT-style “register” GAS from region-style GAS; `acpi_hw_validate_register` only accepts SystemMemory/SystemIO and bounds access width against caller max; non-reduced-hardware code adds PM/GPE helpers.
- Dependencies/integration: underpins many hardware paths through `acpi_hw_read`, `acpi_hw_write`, `acpi_hw_register_read`, `acpi_hw_register_write`, and combined PM1 A/B helpers.
- Risks/study notes: reads/writes may span multiple accesses when bit ranges exceed one transfer width; preserved/ignored-bit handling for PM1/PM2 control/status is encoded here, not at call sites. `PCI_Config` GAS access is explicitly unsupported in this layer.
