# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-meteorlake.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-meteorlake.c`
Purpose: Descriptor for Meteor Lake PCH variants, with separate tables for Meteor Lake-P and Meteor Lake-S.

Important symbols/configuration: two offset families `MTL_P_*` and `MTL_S_*`; `mtlp_soc_data` defines five communities across 289 pads, `mtls_soc_data` defines three communities across 148 pads; groups rely on explicit GPP/GPIO-base tables, including vGPIO banks and special JTAG/SPI groups. Integration role: ACPI IDs `INTC105E` and `INTC1083` both map to MTL-P data, `INTC1082` maps to MTL-S, all via `intel_pinctrl_probe_by_hid`. Dependencies: shared Intel core and PM ops. Risks/study notes: some pad labels reflect internal/virtual signals rather than external pins; descriptor correctness matters for GPIO numbering because the GPIO bases are sparse and large. Two HIDs mapping to the same P data suggests packaging/stepping differences handled entirely in firmware ID.
