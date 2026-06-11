# Research: sources/bpf-next/arch/mips/mm/cex-gen.S

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/cex-gen.S`
- Purpose: generic cache-error exception vector stub.
- Important symbols: `except_vec2_generic`.
- Dependencies/integration: switches KSEG0 to uncached by rewriting `CP0_CONFIG`, then jumps to `cache_parity_error` C handler.
- Risks: tiny early-exception code path; any extra work here risks cache-corruption recursion. Assumes C handler can run after forcing uncached mode.
- Study notes: pure vector glue, intended to fit at the cache error exception slot.
