# Research: sources/bpf-next/kernel/trace/blktrace.c

Source group: `group-003941-87a14728a8f9`
Grouped report: `Docs/researches/groups/group-003941-87a14728a8f9_research.md`

## `sources/bpf-next/kernel/trace/blktrace.c`
- Purpose: Implements block-layer tracing in two modes: classic relay/debugfs blktrace output and integration with the ftrace/event tracing framework, plus sysfs/ioctl control paths.
- Important symbols:
  - Global tracer state: `blk_tr`, `blk_tracer_enabled`, `running_trace_list`, `blk_probes_ref`, `blk_tracer_flags`.
  - Record writers: `record_blktrace_event()`, `record_blktrace_event2()`, `relay_blktrace_event*()`, `__blk_add_trace()`, `trace_note()`.
  - Lifecycle/control: `blk_trace_setup_prepare()`, `blk_trace_setup_finalize()`, `blk_trace_start()`, `blk_trace_stop()`, `blk_trace_remove()`, `blk_trace_ioctl()`, sysfs attribute handlers.
  - Tracepoint callbacks: `blk_add_trace_rq_*`, `blk_add_trace_bio_*`, remap/split/plug/unplug/zone handlers, `blk_register_tracepoints()`.
  - Formatting side: `fill_rwbs()`, `print_one_line()`, `blk_trace_event_print[_binary]()`, `blk_tracer` registration.
  - Configured interfaces: classic debugfs/relay channel, sysfs `trace/` attributes, ioctl `BLKTRACESETUP*` family, and ftrace event `TRACE_BLK`.
- Dependencies/configuration:
  - `CONFIG_BLK_DEV_IO_TRACE` gates most of the classic blktrace/tracer code.
  - `CONFIG_EVENT_TRACING` additionally exports `blk_fill_rwbs()`.
  - Optional cgroup support under `CONFIG_BLK_CGROUP` appends cgroup IDs/names to payloads and formatting.
  - Depends on block tracepoints from `<trace/events/block.h>`, relayfs/debugfs, ftrace ring buffer APIs, and block debugfs locking.
- Integration role:
  - Connects block-layer tracepoints to either relay channels for userspace blktrace or ring-buffer events for the in-kernel `blk` tracer.
  - Provides both per-queue tracing state (`q->blk_trace`) and a global tracer mode via `blk_tracer_enabled`.
  - Registers a custom `TRACE_BLK` event printer and `blk` tracer at init.
- Risks:
  - Versioned payload handling is subtle. The code explicitly normalizes ftrace output to v2 and contains comments about a previous `version==0` sysfs-path bug that could have caused buffer corruption; this is a high-signal area.
  - Locking spans RCU, debugfs queue mutexes, local IRQ disable, relay buffer reservations, and global tracepoint registration refcounting.
  - Binary payload layout depends on optional cgroup ID prefixing; any reader/writer mismatch will corrupt decoding.
  - Formatting and compatibility code preserve old userspace expectations (e.g. synthetic v1 binary output, cgroup ID split), which constrains future changes.
- Study notes:
  - There are effectively three surfaces here: data capture, control plane, and presentation/compatibility.
  - The code distinguishes classic relay blktrace from ftrace-backed block tracing carefully; many branches pivot on `blk_tracer_enabled`.
  - The init path may defer registration via `trace_init_wq`, so startup ordering matters when tracing comes up early.
