# Research: sources/bpf-next/net/ceph/crush/crush_ln_table.h

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/crush/crush_ln_table.h`
- Purpose: holds precomputed lookup tables used by CRUSH straw2 logarithm approximation in the mapper.
- Important symbols and deps: `__RH_LH_tbl` and `__LL_tbl` encode fixed-point reciprocals/log2 values consumed by `crush_ln()` in `mapper.c`.
- Integration, risks, study notes: these tables are ABI/data-format relevant for deterministic placement behavior; despite table-like usage they are declared as writable `static __s64`, not `const`, so accidental mutation would be catastrophic.
