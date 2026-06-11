# Research: sources/bpf-next/arch/powerpc/include/asm/cmpxchg.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cmpxchg.h`
Purpose: architecture implementation of `xchg`/`cmpxchg` families for 8/16/32/64-bit objects using PowerPC load-reserve/store-conditional instructions. It exposes relaxed/local/acquire variants and handles subword atomics even on CPUs lacking `lbarx/lharx`.
Key symbols/config: `BITOFF_CAL`, `XCHG_GEN`, `CMPXCHG_GEN`, `__xchg_*`, `__cmpxchg_*`, `arch_xchg_*`, `arch_cmpxchg_*`, `CONFIG_PPC_HAS_LBARX_LHARX`, `CONFIG_PPC64`. Ordering is encoded through barrier macros from `asm/synch.h`.
Integration/risk/study: This is a core concurrency header with heavy inline asm and endian-sensitive subword masking. The fallback path that emulates byte/halfword cmpxchg inside a 32-bit word is the biggest subtlety and main review surface.
