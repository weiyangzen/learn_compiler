# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic.h

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic.h`
Purpose: Shared backend contract for Intel PMIC opregion implementations.

Important symbols/configuration:
- `struct pmic_table` maps AML opregion addresses to PMIC register/bit semantics.
- `struct intel_pmic_opregion_data` defines backend hooks for power, thermal, policy, MIPI sequence execution, LPAT conversion, and address tables.
- Declares `intel_pmic_install_opregion_handler()`.

Dependencies/integration:
- Backends populate this struct and pass it to the shared core in `intel_pmic.c`.
- Uses `struct regmap` and LPAT conversion table types.

Risks:
- Optional callbacks are common; core code must guard nulls, and feature coverage differs significantly by backend.
- Table semantics vary by backend: `bit` may be a mask, index, or ignored depending on callback implementation.

Study notes:
- This header is the main abstraction boundary between AML-facing infrastructure and PMIC-specific register logic.
