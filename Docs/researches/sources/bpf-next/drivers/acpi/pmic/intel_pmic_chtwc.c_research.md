# Research: sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtwc.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtwc.c`
Purpose: Backend for Cherry Trail Whiskey Cove PMIC power opregion and PMIC-sequence support.

Important symbols/configuration:
- Extensive register constant list for control/VSEL registers.
- `power_table[]` maps many AML addresses to regulator control registers; several unknown rails are explicitly omitted.
- Custom `intel_cht_wc_exec_mipi_pmic_seq_element()` composes an address from I2C client + register.

Dependencies/integration:
- Builtin platform driver `cht_whiskey_cove_pmic` with platform ID `cht_wcove_region`.
- Uses shared Intel core; does not provide thermal table/ops.

Risks:
- Thermal/DPTF opregion support is intentionally absent due to missing documentation.
- MIPI sequence helper rejects client/register addresses wider than 8 bits.
- Power updates treat nonzero `on` as register value `1` regardless of multi-bit masks, so correctness depends on those control fields using LSB enable semantics.

Study notes:
- Comments tie support to non-upstream regulator documentation and external patch lineage.
- This backend is a good example of partial opregion implementation: power yes, thermal no.
