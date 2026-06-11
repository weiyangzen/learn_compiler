# Research: sources/bpf-next/drivers/acpi/pmic/Makefile

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/Makefile`
Purpose: Build wiring for ACPI PMIC opregion drivers.

Important symbols/configuration:
- `intel_pmic.o` is built when `CONFIG_PMIC_OPREGION=y`.
- Each concrete PMIC backend is selected by its corresponding Kconfig symbol.
- `tps68470_pmic.o` is independently keyed off `CONFIG_TPS68470_PMIC_OPREGION`.

Dependencies/integration:
- Establishes the layering where `intel_pmic.o` is shared infrastructure and backend `.o` files provide hardware-specific tables/ops.

Risks:
- Backends rely on `intel_pmic.o`; incorrect Kconfig/Makefile combinations would leave only the core without any concrete provider.

Study notes:
- File layout mirrors the Kconfig split exactly.
