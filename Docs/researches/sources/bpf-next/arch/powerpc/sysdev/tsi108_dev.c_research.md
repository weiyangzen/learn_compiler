# Research: sources/bpf-next/arch/powerpc/sysdev/tsi108_dev.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/tsi108_dev.c`
- Purpose: TSI108 bridge helpers plus OF-based registration of TSI108 ethernet platform devices.
- Key symbols/config: CSR-base helpers (`get_csrbase()`, `get_vir_csrbase()`), `tsi108_eth_of_init()` arch initcall, and population of `hw_info` with MAC/MDIO/PHY/IRQ details from DT.
- Dependencies/integration/risks: depends on OF address/IRQ/MAC helpers and TSI108-specific `hw_info`; visible code assumes several DT properties exist (`mdio-handle`, `phy-handle`, `reg`) and shows a notable integration detail: it prepares an IRQ resource in `r[1]` but registers the platform device with only one resource.
