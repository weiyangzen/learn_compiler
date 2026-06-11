# Research: sources/bpf-next/arch/loongarch/kernel/cacheinfo.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/cacheinfo.c`
- Purpose/keys: populates generic `cpu_cacheinfo` from `current_cpu_data.cache_leaves`, computes cache levels/leaves, and fills shared CPU masks based on SMT sibling and shared-cache flags.
- Deps/role: bridges CPU probe cache descriptors and Linux cacheinfo/topology subsystems.
- Risks/notes: shared-cache inference assumes identical leaf ordering across CPUs and same-node restriction; comments show shared/private determination is flag-byte based.
