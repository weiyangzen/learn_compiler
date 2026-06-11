# Research: sources/bpf-next/include/linux/blktrace_api.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blktrace_api.h`
Purpose: block tracing control/data API, including optional runtime trace state and helper macros for adding trace messages.

Important symbols/configuration: under `CONFIG_BLK_DEV_IO_TRACE`, `struct blk_trace` stores relay channel, masks, bounds, PID/dev filter, dropped counter, and per-CPU buffers. Exported controls include `blk_trace_ioctl`, `blk_trace_setup/startstop/remove`, `blk_trace_shutdown`, and `blk_add_driver_data`. `blk_add_trace_msg` / `blk_add_cgroup_trace_msg` perform RCU-safe trace-note emission. Always available helpers include compat setup struct, `blk_fill_rwbs()`, and request trace accessors `blk_rq_trace_sector()` / `_nr_sectors()`.

Dependencies: `blk-mq.h`, `relay.h`, `compat.h`, UAPI trace definitions, list/block types; optional `sysfs.h` when tracing is enabled.

Integration role: tracing hook layer for the block stack, providing both control-plane setup and data-plane annotation helpers.

Risks: disabled-config macros silently return `-ENOTTY` or no-op, so user/kernel interfaces must handle absent tracing cleanly. Trace sector helpers intentionally zero out passthrough and unset-sector requests, which can affect tooling assumptions.

Study notes: the message macro pattern is a standard RCU-guarded optional subsystem access pattern.
