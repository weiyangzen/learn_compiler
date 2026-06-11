# Research: sources/bpf-next/net/kcm/kcmproc.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/kcm/kcmproc.c`
Procfs reporting for KCM state and aggregate statistics. It exposes per-net `/proc/net/kcm` and `/proc/net/kcm_stats`.

Important symbols and configuration:
- Iteration over mux objects is implemented with `kcm_seq_start/next/stop/show` using RCU on `knet->mux_list`.
- Formatting helpers: `kcm_format_mux_header`, `kcm_format_mux`, `kcm_format_sock`, `kcm_format_psock`.
- `kcm_stats_seq_show` aggregates stats from per-net, per-mux, and per-psock structures under `knet->mutex` and `mux->lock`.
- `CONFIG_PROC_FS` gates the whole file; `kcm_proc_init/exit` register per-net proc entries.

Dependencies and integration role:
- Depends on runtime structures defined by `kcmsock.c` and `net/kcm.h`.
- Pure observability layer; no protocol behavior changes.

Risks and study notes:
- Stats are aggregated across mutable objects using a mix of mutex and spinlock protection; output is observational, not transactional.
- Good entry point for understanding KCM object model: mux -> kcm sockets + psocks.
