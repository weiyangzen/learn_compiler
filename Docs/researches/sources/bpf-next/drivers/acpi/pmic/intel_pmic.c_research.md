# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic.c`
Purpose: Shared Intel PMIC ACPI opregion infrastructure for power, thermal, register, and MIPI PMIC sequence handling.

Important symbols/configuration:
- Opregion IDs: power `0x8d`, thermal `0x8c`, regs `0x8f`.
- `struct intel_pmic_opregion` bundles mutex, LPAT table, regmap, backend ops/data, and register opregion state machine context.
- `intel_pmic_install_opregion_handler()` installs AML address space handlers based on backend tables.
- `intel_soc_pmic_exec_mipi_pmic_seq_element()` is an exported helper for panel init sequences.

Dependencies/integration:
- Requires backend-supplied `struct intel_pmic_opregion_data` from `intel_pmic.h`.
- Uses ACPI LPAT conversion helpers for raw-temp↔temperature translation.
- Integrates with regmap-backed PMIC drivers and ACPI address space handler APIs.

Risks:
- Global singleton `intel_pmic_opregion` means exported MIPI-sequence execution assumes a single active PMIC context.
- Thermal address classification is heuristic on opregion address ranges, so backend tables must align with those conventions.
- `intel_pmic_regs_handler()` accumulates a two-byte register address in mutable context; AML sequencing assumptions matter.

Study notes:
- Power/thermal handlers validate 32-bit accesses and translate AML reads/writes into backend callbacks.
- Register opregion emulates a small command/data mailbox: write address high/low, write value, then trigger read/write via address `4`.
- Cleanup on install failure removes only handlers that were actually installed.
