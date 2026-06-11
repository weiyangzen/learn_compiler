# Research: sources/bpftrace/src/run_bpftrace.cpp

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/run_bpftrace.cpp`
Purpose: drives execution after compilation by validating environment, binding output formatting/buffering, installing signal handlers, and invoking `BPFtrace::run()`. Important symbols/configuration: `check_privileges()` capability checks (`CAP_DAC_READ_SEARCH`, `CAP_DAC_OVERRIDE`, `CAP_BPF`, `CAP_PERFMON`, `CAP_SYS_ADMIN`), `libbpf_print`, `flushing_streambuf`, kernel minimum-version warning, named-parameter resolution, output format selection, and signal flag handlers for `SIGINT`, `SIGTERM`, and `SIGUSR1`. Dependencies: libbpf logging ABI, kernel capability headers, `BPFtrace`, output backends, symbol version helpers, and global debug/hint logging. Integration: this is the main runtime orchestration layer between prepared bytecode/resources and actual program execution/output. Risks/study notes: signal handling is intentionally minimal and flag-based, while output buffering behavior depends on `OutputBufferConfig`; privilege gating is strict and Linux-capability-specific.
