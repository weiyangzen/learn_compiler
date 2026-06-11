# Research: sources/bpf-next/kernel/trace/trace_remote.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_remote.c`
Purpose: implements tracefs-backed “remote tracing” for external producers (firmware/hypervisor/etc.) that write into tracefs-compatible ring buffers which the kernel reads, formats, and exposes.

Important symbols/configuration: `struct trace_remote` owns callbacks, remote ring buffer state, reader counts, locking, tracefs/eventfs nodes, and event metadata; `trace_remote_register()` is the main entry point; `trace_remote_load()/try_unload()/enable_tracing()/disable_tracing()` manage buffer lifecycle; `struct trace_remote_iterator` supports consuming (`trace_pipe`) and non-consuming (`trace`) readers; `TRACEFS_DIR` is `"remotes"`.

Dependencies/integration: depends on `linux/trace_remote.h`, ring-buffer remote APIs (`ring_buffer_alloc_remote`, iterators, poll/consume/peek), tracefs/eventfs, and `remote_event` descriptors with per-event `print` callbacks and field metadata. `trace_remote_alloc_buffer()` and `trace_remote_free_buffer()` are helper APIs exported for callback implementations.

Risks: lifecycle is lock-heavy and stateful. Buffer unload is suppressed while tracing, readers exist, or unread data remains. Per-CPU reader locks are allocated lazily. Event lookup requires events sorted by ascending `id`; `trace_remote_attach_events()` enforces that. Error cleanup in tracefs/eventfs registration is partial and caller-visible failures can leave earlier setup intact.

Study notes: the two reader modes matter. `trace_pipe` consumes live data and schedules periodic polling; `trace` snapshots iteration state via `ring_buffer_iter_*`. Event formatting uses synthetic “format” files built from `remote_event.fields`.
