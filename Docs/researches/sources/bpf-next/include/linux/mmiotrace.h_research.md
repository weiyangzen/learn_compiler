# Research: sources/bpf-next/include/linux/mmiotrace.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmiotrace.h`
- Purpose: interface for kernel MMIO tracing/probing (`kmmio`) and trace event record formats.
- Important symbols/config:
  - `struct kmmio_probe` defines a probed MMIO region with pre/post execution handlers.
  - Registration and lifecycle: `register_kmmio_probe`, `unregister_kmmio_probe`, `kmmio_init`, `kmmio_cleanup`.
  - Under `CONFIG_MMIOTRACE`, helpers expose active state, page-fault handler hook, ioremap/iounmap trace callbacks, and trace printk support; otherwise stubs return no-op defaults.
  - Trace payload structs: `struct mmiotrace_rw` and `struct mmiotrace_map`; opcode enum `mm_io_opcode`.
  - Trace control hooks: `enable_mmiotrace`, `disable_mmiotrace`, `mmio_trace_rw`, `mmio_trace_mapping`.
- Dependencies/integration:
  - Bridges page fault handling, ioremap tracking, and trace infrastructure for observing MMIO accesses.
- Risks:
  - Probing MMIO at fault/trace level is intrusive; correctness depends on exact handler semantics and config enabling.
  - `kmmio_handler()` is invoked from fault paths, so sleeping/locking constraints are strict.
- Study notes:
  - This is specialized instrumentation infrastructure, not normal driver MMIO API.
