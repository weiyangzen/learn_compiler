# Research: sources/bpf-next/arch/mips/mm/cex-sb1.S

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/cex-sb1.S`
- Purpose: SB1-specific cache-error vector with optional fast recovery for certain recoverable icache faults.
- Important symbols: `except_vec2_sb1`, `handle_vec2_sb1`.
- Dependencies/integration: may invalidate all ways of an icache set and `eret`, otherwise switches to uncached mode and jumps into `sb1_cache_error()` in C.
- Risks: recovery path avoids clobbering registers by saving `k0/k1` in low memory, which comments admit is vulnerable if another CPU reenters simultaneously. Dcache-recoverable cases are treated as unrecoverable here.
- Study notes: this vector contains more policy than the generic and Octeon variants.
