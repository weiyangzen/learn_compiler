# Research: sources/bpf-next/drivers/edac/loongson_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/loongson_edac.c`
- Purpose: minimal ACPI platform EDAC driver for a Loongson memory controller that exposes only aggregate correctable-error counters.
- Key symbols: `struct loongson_edac_pvt` stores the MMIO base and last-seen CE count; `read_ecc()` sums four chip-select byte counters from `ECC_CS_COUNT_REG`; `edac_check()` reports only positive deltas as corrected errors.
- Dependencies/integration: one-channel/one-slot `mem_ctl_info`, ACPI match `LOON0010`, platform-resource MMIO mapping via `devm_platform_ioremap_resource()`, polling-only EDAC mode.
- Risks/study notes: `dimm_config_init()` sets `size = -1` and converts it to pages, which yields a bogus huge DIMM size placeholder; no uncorrectable-error path or address localization exists; counter wraparound is not handled beyond ignoring non-positive deltas.
