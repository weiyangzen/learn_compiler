# Research: sources/bpf-next/arch/arm/mach-pxa/addr-map.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/addr-map.h`
Purpose: canonical physical/virtual address map for PXA chip-select regions and major MMIO windows. Key symbols/config: `PXA_CS*`, `PERIPH_*`, `SMEMC_*`, `DMEMC_*`, `NAND_*`, `IMEMC_*`; note separate `PXA300_CS*` and `PXA3xx_CS*` definitions. Dependencies/integration: used by map-io code and low-level drivers to set up static mappings consistently. Risks/study notes: virtual windows are fixed legacy mappings, so mixing them with raw physical addresses incorrectly is an easy porting bug.
