# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtcrc.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtcrc.c`
Purpose: Minimal Cherry Trail Crystal Cove backend mainly to enable generic MIPI PMIC sequence execution.

Important symbols/configuration:
- `intel_chtcrc_pmic_opregion_data` provides only LPAT conversion and `pmic_i2c_address = 0x6e`.
- No power or thermal tables are defined.

Dependencies/integration:
- Builtin platform driver `cht_crystal_cove_pmic`.
- Relies on shared core’s generic register-sequence path rather than implementing rich opregions.

Risks:
- No explicit power/thermal opregion support exists here; AML expectations beyond register-sequence support would not be satisfied.
- Comment explicitly notes lack of documentation.

Study notes:
- This file is intentionally sparse and mainly exists as a compatibility shim for display/panel PMIC sequences.
