# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debug.c

Source group: `group-001369-e7a37aec2839`
Grouped report: `Docs/researches/groups/group-001369-e7a37aec2839_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debug.c`
Purpose: implements KFD debug-trap event delivery, runtime/debugger coordination, per-device watchpoints, and device/queue/process exception querying for the newer debug ABI.

Important symbols/configuration:
- Event path: `kfd_dbg_ev_raise`, `kfd_dbg_ev_query_debug_event`, `debug_event_write_work_handler`, `kfd_set_dbg_ev_from_interrupt`.
- Runtime bridge: `kfd_dbg_send_exception_to_runtime`, plus runtime-related states embedded in `kfd_process->runtime_info`.
- Trap session control: `kfd_dbg_trap_enable`, `activate`, `deactivate`, `disable`.
- Execution control: `kfd_dbg_trap_set_wave_launch_override`, `set_wave_launch_mode`, `set_flags`.
- Watchpoints: `kfd_dbg_trap_set_dev_address_watch`, `clear_dev_address_watch`, device watch-id allocation helpers.
- Snapshot/query helpers: `kfd_dbg_trap_query_exception_info`, `kfd_dbg_trap_device_snapshot`.

Dependencies:
- KFD process/queue/device structures from `kfd_priv.h`.
- Queue manager/debug runlist helpers from `kfd_device_queue_manager.h`.
- Topology lookups for device capabilities.
- AMDGPU debug hooks via `kfd2kgd` and MES integration.

Integration role:
- Consumes interrupts/exceptions from hardware-facing code, stores exception state on queues/devices/processes, and signals debuggers through a file descriptor write.
- Coordinates debugger state with runtime mode, queue suspension/resume, GFX-off control, VMID reservation, and MES shader-debugger programming.
- Serves as the implementation behind `AMDKFD_IOC_DBG_TRAP` operations dispatched in `kfd_chardev.c`.

Risks:
- Concurrency is delicate: `event_mutex`, `p->mutex`, workqueues, and semaphore handshakes are all involved in debug/runtime transitions.
- Watchpoint ownership is per-device and globally capacity-limited (`MAX_WATCH_ADDRESSES == 4`); failure/unwind paths must release IDs correctly.
- Exception data for VM faults is heap-backed and optionally cleared on query; lifetime mistakes would leak or stale-read.
- Activation/deactivation toggles hardware state (`enable_debug_trap`, `disable_debug_trap`, GFX off, runlist refresh); partial failure handling is critical.

Study notes:
- The code cleanly separates notification state from hardware programming; follow `kfd_dbg_trap_enable -> activate -> event raise/query`.
- Many branches depend on ASIC features (`per_vmid`, MES, CWSR workaround, GWS support) exposed by helpers in `kfd_debug.h`.
