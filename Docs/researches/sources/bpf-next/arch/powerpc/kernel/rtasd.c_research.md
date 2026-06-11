# Research: sources/bpf-next/arch/powerpc/kernel/rtasd.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rtasd.c`
- Purpose: RTAS event scanning/logging daemon infrastructure, bridging firmware event logs to kernel logs, NVRAM, and `/proc/powerpc/rtas/error_log`.
- Important symbols: `pSeries_log_error()` is the central ingest path; `do_event_scan()` repeatedly invokes `event-scan`; `rtas_event_scan()` is the delayed-work scheduler that rotates across CPUs and optionally enables surveillance after first pass; `rtas_log_read()` exposes a ring buffer to userspace.
- Dependencies: `rtas_call()`, `rtas_get_error_log_max()`, NVRAM helpers, workqueues, procfs, CPU topology, and RTAS error-log parsing macros from headers.
- Integration role: persistent RTAS platform event handling lives here; `rtas_flash.c` explicitly cancels this worker before flashing to avoid lockup issues.
- Risks: multiple global counters/buffers (`rtas_log_buf`, `error_log_cnt`, `logging_enabled`) rely on spinlock discipline; event-scan loop treats `error == 0` as “event returned” and anything else as stop/skip; PRRN events are specially ignored; buffer sizing depends on firmware-provided max log size.
- Study notes: there are two output modes, full hex dump vs summary, controlled by boot param `rtasmsgs=`; surveillance watchdog support is opt-in via `surveillance=` and depends on `rtas_set_indicator()`.
