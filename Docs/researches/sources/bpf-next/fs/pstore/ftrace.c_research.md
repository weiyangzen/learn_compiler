# Research: sources/bpf-next/fs/pstore/ftrace.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/ftrace.c`
- Purpose: records function-trace events into pstore and exposes a debugfs knob to enable/disable live capture.
- Important symbols: `pstore_ftrace_call()` as the `ftrace_ops` callback; IP mangling helpers `adjust_ip()` / `decode_ip()` for KASLR handling; debugfs control via `record_ftrace` and `pstore_knob_fops`; log merge helper `pstore_ftrace_combine_log()`.
- Dependencies/config: requires `CONFIG_PSTORE_FTRACE`, `ftrace`, debugfs, SMP/CPU encoding helpers, and a backend `psinfo->write`.
- Integration role: frontend module plugged by `platform.c`; writes `struct pstore_ftrace_record` records that `inode.c` later formats for user reading.
- Risks: callback runs in hot tracing context with IRQs disabled and recursion avoidance only; ordering is based on a non-atomic `pstore_ftrace_stamp`, explicitly favoring speed over perfect correctness.
- Study notes: the key ABI is the binary layout of `struct pstore_ftrace_record` plus the timestamp/CPU encoding helpers used across writer and reader paths.
