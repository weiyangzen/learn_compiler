# Research: sources/bpf-next/arch/arm/mach-pxa/pxa2xx.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa2xx.c`
Purpose: small PXA2xx-common helpers outside the family-specific SoC files. Key symbols/config: `pxa2xx_clear_reset_status()` writes `RCSR`, and `pxa2xx_smemc_get_sdram_rows()` derives SDRAM row count from `MDCNFG` using `drac0/drac2`. Dependencies/integration: reset code and SMEMC consumers can call these helpers independent of exact PXA2xx subtype. Risks/study notes: `sdram_rows` is cached after first read; correctness depends on `MDCNFG` fields and enabled-bank bits.
