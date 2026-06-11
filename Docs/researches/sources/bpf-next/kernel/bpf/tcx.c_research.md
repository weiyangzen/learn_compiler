# Research: sources/bpf-next/kernel/bpf/tcx.c

Source group: `group-003906-cddbd45d4567`
Grouped report: `Docs/researches/groups/group-003906-cddbd45d4567_research.md`

## `sources/bpf-next/kernel/bpf/tcx.c`
- Purpose: TCX attach/detach/query/link backend for `BPF_PROG_TYPE_SCHED_CLS` programs on ingress/egress device hooks using the generic multi-program (`bpf_mprog`) infrastructure.
- Important symbols/configuration: `tcx_prog_attach()`, `tcx_prog_detach()`, `tcx_prog_query()`, `tcx_uninstall()` for non-link paths; `tcx_link_attach()`, `tcx_link_release()`, `tcx_link_update()`, `tcx_link_fill_info()` for link-based lifecycle; link ops table `tcx_link_lops`.
- Dependencies/integration: depends on RTNL locking, current net namespace/device lookup, `net/tcx.h` entry helpers (`tcx_entry_fetch*`, `tcx_entry_update`, `tcx_entry_sync`, `tcx_skeys_*`), and generic `bpf_mprog_attach/detach/query/commit/clear_all`.
- Integration role: this is the syscall-facing glue between generic BPF link/program attach semantics in `syscall.c` and the per-device TCX datapath state. It converts BPF attach flags, replace semantics, relative positioning, and revision checks into `bpf_mprog` operations.
- Risks: all state transitions happen under RTNL and often replace the active entry atomically; bugs would affect live traffic hooks. `tcx_uninstall()` also nulls `link->dev` for live links, so detach/update paths must tolerate a disappearing device and return `-ENOLINK`/`-ENOENT`.
- Study notes: compare non-link `tcx_prog_attach/detach` with link-backed `tcx_link_prog_attach/release/update`; the former manages standalone prog refs, the latter binds ownership to `struct bpf_link`.
