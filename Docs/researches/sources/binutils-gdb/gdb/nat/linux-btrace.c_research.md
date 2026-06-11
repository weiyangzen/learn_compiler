# Research: sources/binutils-gdb/gdb/nat/linux-btrace.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-btrace.c`
- Purpose: Linux implementation of branch tracing using `perf_event`, supporting BTS and Intel PT collection, setup, teardown, and reads.
- Important symbols/configuration: CPU/vendor detection (`btrace_this_cpu`, `intel_supports_bts`), perf ring-buffer helpers (`perf_event_read`, `perf_event_read_all`), enable paths (`linux_enable_bts`, `linux_enable_pt`), read paths (`linux_read_bts`, `linux_read_pt`), and sysfs feature/config parsing for Intel PT.
- Dependencies/integration: gated by `HAVE_LINUX_PERF_EVENT_H` and `SYS_perf_event_open`; uses `linux_btrace_target_info`, `btrace_*` data/config types, regcache PC reads, `/proc/kallsyms`, `/sys/bus/event_source/devices/intel_pt/*`, and `scoped_fd`/`scoped_mmap`.
- Risks/study notes: this code is heavy on kernel ABI details and race handling. BTS reads retry because the kernel may still be appending records; PT delta reads are unsupported because `aux_head` wraps. Buffer size normalization to powers of two and mmap layout handling are critical.
