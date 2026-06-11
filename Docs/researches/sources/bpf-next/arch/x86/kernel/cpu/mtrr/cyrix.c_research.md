# Research: sources/bpf-next/arch/x86/kernel/cpu/mtrr/cyrix.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mtrr/cyrix.c`
Legacy Cyrix ARR backend, including direct CCR/ARR register manipulation, cache/PGE disable-restore sequencing, and special handling for ARR7’s larger minimum granularity. Key functions are `cyrix_get_arr()`, `cyrix_get_free_region()`, `prepare_set()/post_set()`, and `cyrix_set_arr()`, exported via `cyrix_mtrr_ops`. Dependencies include Cyrix-specific port/register helpers and low-level cache control. Risks are hardware sensitivity and ordering: ARR programming requires exact interrupt/cache/TLB choreography, and type encodings differ between ARR0-6 and ARR7.
