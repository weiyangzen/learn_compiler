# Research: sources/bpf-next/tools/perf/util/cpumap.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cpumap.c`
- Purpose: CPU map creation/printing/topology-adjacent helpers, including decoding serialized perf CPU map records and building aggregation maps.
- Important symbols/config: `cpu_map__new_data` for CPUS/MASK/RANGE record formats; `perf_cpu_map__empty_new`; `cpu_aggr_map__new`; topology readers `cpu__get_socket_id/die_id/cluster_id/core_id/node`; global max CPU/node discovery and online map cache.
- Dependencies: sysfs helpers, internal `perf_cpu_map` alloc/get APIs, bitmap helpers, rc-check accessors, and Linux directory/sysfs traversal.
- Integration role: converts ABI cpu map payloads from perf.data, supplies human-readable list/mask printers, and computes aggregation identities used by stat/report paths.
- Risks: several globals (`max_cpu_num`, `cpunode_map`, cached online map) are lazily initialized and not strongly synchronized; deserialization rejects values above `INT16_MAX`; `cpu__setup_cpunode_map` trusts sysfs directory contents heavily.
- Study notes: `perf_record_cpu_map_data__read_one_mask` contains 32-bit vs 64-bit host-word handling, which is important for on-disk compatibility. `cpu_map__snprint` compresses contiguous CPU ranges; `cpu_map__snprint_mask` emits hexadecimal masks grouped every 32 bits.
