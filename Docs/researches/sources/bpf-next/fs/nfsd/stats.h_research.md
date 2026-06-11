# Research: sources/bpf-next/fs/nfsd/stats.h

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/stats.h`
- Purpose: inline counter update helpers for knfsd statistics plus proc registration prototypes.
- Important symbols: helpers such as `nfsd_stats_rc_hits_inc`, `nfsd_stats_rc_misses_inc`, `nfsd_stats_fh_stale_inc`, `nfsd_stats_io_read_add`, `nfsd_stats_io_write_add`, `nfsd_stats_payload_misses_inc`, `nfsd_stats_drc_mem_usage_add/sub`, and v4-only `nfsd_stats_wdeleg_getattr_inc`.
- Integration role: wraps `percpu_counter_*` operations on `nn->counter[...]` and, for some IO/FH metrics, also updates per-export stats via `exp->ex_stats->counter[...]`.
- Dependencies: relies on `uapi/linux/nfsd/stats.h` for enum indices and on `struct nfsd_net` / `struct svc_export` definitions pulled indirectly from other headers.
- Risks: these helpers encode the intended aggregation model; forgetting the paired export-level increment would silently skew per-export observability while namespace totals still look correct.
- Study notes: small but useful for tracing where counters seen in `stats.c` are bumped in request-handling or cache code.
