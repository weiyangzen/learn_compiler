# Research: sources/bpf-next/arch/x86/kernel/cpu/mtrr/amd.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mtrr/amd.c`
Legacy AMD K6-family MTRR-like backend using `MSR_K6_UWCCR` rather than generic Intel MTRRs. `amd_get_mtrr()`, `amd_set_mtrr()`, and `amd_validate_add_page()` encode the unusual inverted-mask, 128 KiB granularity format and only permit UC/WC types. It plugs into the generic MTRR layer via `amd_mtrr_ops`. Risk centers on old hardware semantics: alignment/power-of-two constraints are easy to violate, and the code relies on precise bit arithmetic and cache-flush ordering.
