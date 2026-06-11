# Research: sources/bpf-next/fs/nfsd/stats.c

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/stats.c`
- Purpose: implements `/proc/net/rpc/nfsd` reporting for knfsd statistics using `seq_file`.
- Important symbols: `nfsd_show()` formats reply-cache, stale-FH, IO, thread-count, deprecated placeholder lines, generic RPC stats, and v4 per-op counters; `DEFINE_PROC_SHOW_ATTRIBUTE(nfsd)` creates proc ops; `nfsd_proc_stat_init/shutdown()` register/unregister the proc entry through sunrpc helpers.
- Integration role: reads per-netns counters from `struct nfsd_net` via `net_generic(net, nfsd_net_id)` and `percpu_counter_sum_positive()`. Thread count comes from global `nfsd_th_cnt`, while RPC stats come from `svc_seq_show()`.
- ABI/user-visible behavior: proc output format is textual and stable-looking, including deliberately retained deprecated fields (`fh` extras, thread histogram, `ra`) for compatibility.
- Configuration: `CONFIG_NFSD_V4` adds `proc4ops` and `wdeleg_getattr` lines.
- Risks: proc formats are de facto user ABI; even deprecated zeros likely cannot change freely. The mixture of per-net and global thread counters means consumers should not assume all fields are namespace-local.
- Study notes: useful when correlating runtime behavior with counters updated in `stats.h` and request paths in dispatch/VFS code.
