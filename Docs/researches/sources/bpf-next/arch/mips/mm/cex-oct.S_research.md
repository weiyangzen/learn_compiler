# Research: sources/bpf-next/arch/mips/mm/cex-oct.S

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/cex-oct.S`
- Purpose: Octeon cache-error vector handling with recoverable vs non-recoverable split.
- Important symbols: `except_vec2_octeon`, `handle_cache_err`.
- Dependencies/integration: stores D-cache `CP0_CACHEERR` into `cache_err_dcache[core_id]`, branches to `cache_parity_error_octeon_{recoverable,non_recoverable}` in `c-octeon.c`.
- Risks: comments note erratum-driven ordering: D-cache error must be read before any cache/DRAM access. Nested exceptions go straight to fatal handler.
- Study notes: the two-stage jump keeps the first vector under the size limit.
