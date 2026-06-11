## `sources/bpf-next/kernel/workqueue.c`
Purpose: core Linux workqueue implementation for deferred execution in process or BH/softirq context. This file owns worker-pool lifecycle, queueing/cancel/flush APIs, concurrency management, unbound affinity/topology handling, rescuer logic for reclaim-safe queues, sysfs exposure, freezer integration, CPU hotplug, and watchdog diagnostics.

Important symbols/configuration:
- Core types: `worker_pool`, `pool_workqueue`, `workqueue_struct`, `wq_node_nr_active`, `wq_flusher`, `wq_device`.
- Pool/worker state: `enum worker_pool_flags`, `enum worker_flags`, `enum work_cancel_flags`, `enum pool_workqueue_stats`.
- Public/system queues exported here: `system_wq`, `system_unbound_wq`, `system_highpri_wq`, `system_bh_wq`, `system_dfl_wq`, etc.
- Queueing/cancellation APIs: `queue_work_on()`, `queue_work_node()`, `queue_delayed_work_on()`, `mod_delayed_work_on()`, `queue_rcu_work()`, `flush_work()`, `flush_delayed_work()`, `cancel_work_sync()`, `disable_work_sync()`, `destroy_workqueue()`.
- Allocation/configuration APIs: `alloc_workqueue_noprof()`, `devm_alloc_workqueue_noprof()`, `apply_workqueue_attrs()`, `workqueue_set_max_active()`, `workqueue_set_min_active()`.
- Runtime knobs via module params/sysfs: `cpu_intensive_thresh_us`, `cpu_intensive_warning_thresh`, `power_efficient`, `cache_shard_size`, `debug_force_rr_cpu`, `default_affinity_scope`, watchdog params, global unbound `cpumask`.
- Compile-time feature branches materially change behavior: `CONFIG_PREEMPT_RT`, `CONFIG_WQ_CPU_INTENSIVE_REPORT`, `CONFIG_SYSFS`, `CONFIG_SMP`, `CONFIG_FREEZER`, `CONFIG_WQ_WATCHDOG`, `CONFIG_LOCKDEP`, `CONFIG_DEBUG_OBJECTS_WORK`.

Dependencies:
- Heavy kernel integration: scheduler hooks (`wq_worker_running/sleeping/tick`), timers, RCU, kthreads, cpumasks/topology, hotplug, lockdep, sysfs/device model, debug objects, softirq/BH, freezer, NUMA, housekeeping, KVM pause detection.
- Uses `workqueue_internal.h` for `struct worker` and scheduler hook declarations.
- Uses tracepoints from `trace/events/workqueue.h`.

Integration role:
- This is the implementation backing `<linux/workqueue.h>` semantics. Most external callers interact only through exported APIs and `work_struct`/`delayed_work`.
- `pool_workqueue` is the bridge from user-visible `workqueue_struct` to execution `worker_pool`.
- Bound pools enforce per-CPU concurrency; unbound queues map CPUs to pools via affinity pods and per-node `nr_active`.
- Rescue workers (`WQ_MEM_RECLAIM`) provide forward progress when worker creation may deadlock under memory pressure.
- Early/late init path is staged: `workqueue_init_early()`, `workqueue_init()`, `workqueue_init_topology()`.

Risks:
- Extremely lock- and memory-ordering-sensitive: comments around `set_work_pool_and_clear_pending()`, `pwq_tryinc_nr_active()`, and flush/cancel paths show correctness depends on specific barriers and lock nesting.
- Queue/cancel races are subtle; `try_to_grab_pending()` and barrier insertion must preserve linked-work and flush semantics.
- CPU hotplug and unbound affinity changes can temporarily alter locality or disable concurrency management (`POOL_DISASSOCIATED`).
- Ordered/unbound workqueues rely on plugged/unplugged pwq transitions; changing `max_active` or attrs incorrectly would break ordering.
- Some features are context-restricted: BH vs threaded workers, flush from reclaim paths, delayed-work destruction caveat in `destroy_workqueue()`.

Study notes:
- Read around `__queue_work()`, `process_one_work()`, `pwq_tryinc_nr_active()/pwq_dec_nr_active()`, and flush/cancel helpers first; they define the main state machine.
- The file documents field ownership with lock annotations (`L`, `WQ`, `PW`, `PR`, etc.); these are essential for reviewing any change.
- Topology-aware unbound behavior is implemented late in the file through pod types (`CPU`, `SMT`, `CACHE`, `CACHE_SHARD`, `NUMA`, `SYSTEM`), not in the hot queueing path.

## `sources/bpf-next/kernel/workqueue_internal.h`
Purpose: internal header shared by workqueue core and closely related kernel code. It defines the private `struct worker` execution state and exposes scheduler hook entry points.

Important symbols/configuration:
- `struct worker` carries queue-execution state:
  - queue membership via `entry`/`hentry`
  - current execution fields: `current_work`, `current_func`, `current_pwq`, `current_at`, `current_start`, `current_color`
  - lifecycle/accounting: `sleeping`, `last_func`, `scheduled`, `task`, `pool`, `node`, `last_active`, `flags`, `id`
  - debug text: `desc`
  - rescuer binding: `rescue_wq`
- `current_wq_worker()` is the key helper to detect whether `current` is a workqueue worker, guarded by `in_task()` and `PF_WQ_WORKER`.
- Declares scheduler/workqueue bridge hooks: `wq_worker_running()`, `wq_worker_sleeping()`, `wq_worker_tick()`, `wq_worker_last_func()`.

Dependencies:
- Includes public `linux/workqueue.h` plus `kthread.h` and `preempt.h`.
- Relies on externally defined `WORKER_DESC_LEN`, `PF_WQ_WORKER`, `struct pool_workqueue`, and `struct workqueue_struct`.

Integration role:
- This header is the shared contract between `workqueue.c` and code that needs worker identity/scheduler callbacks.
- The `worker` layout is central to pool bookkeeping, debugging output, rescuer behavior, and scheduler-based concurrency management.

Risks:
- Fields have implicit locking rules defined in `workqueue.c`; this header alone is not sufficient for safe mutation.
- `current_wq_worker()` depends on `PF_WQ_WORKER` correctness; stale flag handling would affect scheduler hooks and identity/debug features.

Study notes:
- Use this header together with the locking-rule block in `workqueue.c`; the struct comments explicitly defer that context there.
- The `scheduled` list and `current_*` fields are the most important for understanding collision handling, chained work, and flush barriers.

## `sources/bpf-next/lib/842/842.h`
Purpose: format-definition header for the software 842 compression/decompression implementation. It documents the bitstream layout and defines opcode/action constants used by encoder/decoder code.

Important symbols/configuration:
- Special opcodes: `OP_REPEAT` (`0x1B`), `OP_ZEROS` (`0x1C`), `OP_SHORT_DATA` (`0x1D`, software-only), `OP_END` (`0x1E`).
- Bit widths: `OP_BITS`, `REPEAT_BITS`, `SHORT_DATA_BITS`, `I2_BITS`, `I4_BITS`, `I8_BITS`, `CRC_BITS`.
- Action encoding masks: `OP_ACTION`, `OP_ACTION_INDEX`, `OP_ACTION_DATA`, `OP_ACTION_NOOP`, `OP_AMOUNT`.
- Action constants used by template tables: `D2`, `D4`, `D8`, `I2`, `I4`, `I8`, `N0`.
- `OPS_MAX` (`0x1a`) marks the highest normal template code before special opcodes.

Dependencies:
- Kernel helpers for bit/CRC/unaligned access: `<linux/bitops.h>`, `<linux/crc32.h>`, `<linux/unaligned.h>`.
- Includes `<linux/sw842.h>`, so this header is part of the public/private interface to the software 842 implementation.

Integration role:
- Serves as the shared ABI/spec layer for 842 codec code: decompressor template tables, parser bit widths, and compressor emission rules must match these constants exactly.
- The comment block is effectively the format specification for block layout, template semantics, and the ring-buffer interpretation of index ops.

Risks:
- `OP_SHORT_DATA` is explicitly software-only and incompatible with hardware 842 decompression; code using it must avoid hardware paths.
- The bit widths for indexed references (`I2/I4/I8`) are part of the format contract; any mismatch between encoder/decoder tables would corrupt output.
- `OPS_MAX` excludes special opcodes, so table-driven code must keep special-case handling separate.

Study notes:
- The top comment is the key artifact here: it explains template rows, arg interpretation, ring-buffer indexing, and end/padding rules.
- For code review, verify that any template table or bit reader/writer uses these exact widths and preserves the software-only restriction around `OP_SHORT_DATA`.
