# Research: sources/bpf-next/sound/soc/intel/avs/debugfs.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/debugfs.c`
Purpose: debugfs surface for firmware logs, SRAM windows, probe points, and trace control. Key logic includes FIFO-backed `strace`, raw reads of FW/debug windows, IPC-based probe point connect/disconnect, and `enable_logs()` / `disable_logs()` which coordinate runtime PM and D0ix with firmware log enablement. Dependencies include debugfs, kfifo, AVS IPC APIs, logging callbacks from platform DSP ops, and helper parsers like `parse_int_array_user()`. Integration role: operator/developer tooling for inspecting firmware state and connecting debug probes at runtime. Risks/study notes: `strace_open()` returns `-EBUSY` if FIFO already initialized but increments the module refcount first, so that error path deserves scrutiny; log enablement intentionally forces D0i0 while active.
