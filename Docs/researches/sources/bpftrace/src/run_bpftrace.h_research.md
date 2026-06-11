# Research: sources/bpftrace/src/run_bpftrace.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/run_bpftrace.h`
Purpose: exposes the runtime entrypoints for privilege checks, libbpf logging, and full bpftrace execution. Important symbols: `libbpf_print`, `check_privileges`, and `run_bpftrace(...)` with optional output-buffer configuration. Dependencies: `bpftrace.h` and output buffer mode definitions. Integration: lightweight declaration layer used by the CLI/runtime driver code. Risks/study notes: the interface couples execution to `BPFtrace`, AST C definitions, and `BpfBytecode`, so this is the narrow seam for higher-level command wrappers.
