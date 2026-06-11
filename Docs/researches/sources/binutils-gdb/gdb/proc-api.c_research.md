# Research: sources/binutils-gdb/gdb/proc-api.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/proc-api.c`
- Purpose: tracing/debugging layer for Solaris `/proc` API interactions, mainly pretty-printing control writes and syscall wrappers used when `PROCFS_TRACE` is enabled.
- Important state/config: `procfs_trace`, `procfs_file`, and `procfs_filename` control whether traces are emitted and where. `prepare_to_trace` lazily opens the output file. CLI registration adds `set/show procfs-trace` and `set/show procfs-file`.
- Core wrappers: `write_with_trace`, `lseek_with_trace`, `open_with_trace`, `close_with_trace`, `wait_with_trace`, and `procfs_note`. They log operations, then call the real libc/syscall functions.
- Decode tables: `rw_table` maps `/proc` control opcodes like `PCSET`, `PCSFAULT`, `PCRUN`, etc. to symbolic names/descriptions. `write_with_trace` special-cases structured payloads and uses helpers from `proc-utils.h` to pretty-print signal/fault/syscall sets.
- Integration role: `proc-utils.h` conditionally macro-redefines `write`, `lseek`, `ioctl`, `open`, `close`, `wait` to these wrappers under `PROCFS_TRACE`, so other `/proc` code can be instrumented without invasive call-site changes.
- Dependencies: Solaris `/proc` headers, `info_verbose`, pretty-printers from `proc-events.c` / `proc-flags.c` / `proc-why.c`, and standard file descriptors/syscalls.
- Risks/study notes: tracing is global and file-backed, not thread-safe, and assumes Solaris control-word layouts. `ioctl_with_trace` is declared in the header but not defined in this snippet, so its implementation lives elsewhere. Logging paths mix stdout and file output based on configuration.
