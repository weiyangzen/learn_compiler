# Research: sources/bpf-next/include/linux/pxa2xx_ssp.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pxa2xx_ssp.h`
Purpose: extensive register/bit definition and helper API for PXA-family SSP controllers and descendants. Important content includes register offsets, many SoC-specific bitfields/threshold macros, `enum pxa_ssp_type`, `struct ssp_device`, low-level read/write/enable/disable helpers, and optional request/free APIs under `CONFIG_PXA_SSP`. Integration is hardware-driver facing and ABI/tooling relevant at the register level; risks are SoC variation, large macro surface with overlapping meanings, and config stubs returning `NULL` for controller acquisition.
