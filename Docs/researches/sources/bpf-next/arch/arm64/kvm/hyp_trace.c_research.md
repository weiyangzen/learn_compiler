# Research: sources/bpf-next/arch/arm64/kvm/hyp_trace.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp_trace.c`
- Purpose: host-side setup for non-VHE hypervisor tracing buffers, clock synchronization, event registration, and tracefs control.
- Important symbols: `hyp_clock` delayed-work state estimates mult/shift conversion from counter cycles to boot time; `hyp_trace_load()`/`hyp_trace_unload()` allocate, map/share, and load trace buffers into hyp; `hyp_trace_enable_tracing()`, `hyp_trace_swap_reader_page()`, `hyp_trace_reset()`, `hyp_trace_enable_event()` are `trace_remote_callbacks`.
- Buffer management: allocates a `struct hyp_trace_desc`, backing `simple_buffer_page` arrays for all CPUs, maps them into hyp (`create_hyp_mappings()` or page sharing), and then calls `__tracing_load`/`__tracing_unload` via `kvm_call_hyp_nvhe`.
- Clock handling: `__hyp_clock_work()` periodically compares hyp counter snapshots against kernel boot time, recomputes `mult/shift`, warns if drift exceeds 1us, and pushes calibration into hyp with `__tracing_update_clock`.
- Event plumbing: `hyp_trace_init_events()` assigns stable IDs to `__hyp_events_*` and `__hyp_event_ids_*`; tracefs exposes `write_event` and `trace_clock`.
- Dependencies/config: only active for nVHE-style tracing flows, depends on `trace_remote`, tracefs, simple ring buffer APIs, KVM hyp calls, and `CONFIG_ARM_ARCH_TIMER_OOL_WORKAROUND` constraints.
- Integration role: bridges Linux tracing infrastructure with EL2-resident trace production.
- Risks: page sharing/unsharing must unwind correctly across CPUs/pages on partial failure; clock estimation assumes architected counter behavior and explicitly rejects some timer workarounds.
- Study notes: read as three pieces: hyp clock calibration, shared buffer lifecycle, and tracefs/remote-trace callback registration.
