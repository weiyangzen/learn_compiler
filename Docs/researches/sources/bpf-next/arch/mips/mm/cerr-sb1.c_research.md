# Research: sources/bpf-next/arch/mips/mm/cerr-sb1.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/cerr-sb1.c`
- Purpose: detailed Sibyte SB1 cache-error decoder and reporter.
- Important symbols: `sb1_cache_error()`, `extract_ic()`, `extract_dc()`, parity/ECC helpers, CP0 error bit definitions, optional bus-watcher integration.
- Dependencies/integration: paired with `cex-sb1.S`, reads raw cache tags/data through cache ops and CP0 registers, may inspect external bus error registers.
- Risks: diagnostic code is architecture-specific and invasive; comments explicitly note unsafe L2 tag access on some errata. Fatal path usually ends in `panic()` or permanent stall.
- Study notes: this is debugging/recovery infrastructure, not steady-state MM logic.
