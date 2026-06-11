# Research: sources/bpf-next/drivers/extcon/extcon-intel-mrfld.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-intel-mrfld.c`
- Purpose: Basin Cove PMIC extcon driver focused on USB ID / host-role detection.
- Important symbols: `struct mrfld_extcon_data`, `mrfld_extcon_get_id()` which compensates for PMIC A0/B0 polarity differences, `mrfld_extcon_role_detect()`, and IRQ-driven status-diff logic in `mrfld_extcon_cable_detect()`.
- Integration/deps: parent Intel PMIC regmap, extcon, shared IRQ, and registers from `intel_soc_pmic_mrfld.h`.
- Risks/study notes: despite the supported-cable list including many charger types, visible runtime logic only sets `EXTCON_USB_HOST`; charger classification is not implemented here. Probe also reads `BCOVE_SCHGRIRQ1` without checking the return value in the final cache-sync step.
