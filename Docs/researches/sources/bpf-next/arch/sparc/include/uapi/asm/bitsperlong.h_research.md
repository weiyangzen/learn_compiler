# Research: sources/bpf-next/arch/sparc/include/uapi/asm/bitsperlong.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/bitsperlong.h`
Purpose: choose `__BITS_PER_LONG` for SPARC 32-bit vs 64-bit UAPI builds. Important symbols/config: compile-time branch on `__sparc__` and `__arch64__`, then include of `asm-generic/bitsperlong.h`. Integration/risk/study: small but ABI-critical; the include guard name still says `ALPHA`, which is cosmetic but worth noting.
