# Research: sources/bpf-next/arch/loongarch/include/asm/cacheops.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cacheops.h`
Enumerates cache operation encodings for `cacop`. It defines leaf IDs, invalidate/writeback classes, and precomposed per-leaf op constants such as `Index_Writeback_Inv_LEAF*`. This is a pure ABI/tooling constants header consumed by cache maintenance code; study it together with `cacheflush.h`.
