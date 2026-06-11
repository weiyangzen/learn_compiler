# Research: sources/bpf-next/io_uring/bpf_filter.h

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/bpf_filter.h`
- Purpose: public-internal interface for BPF filter registration/execution.
- Important symbols: `io_register_bpf_filter`, `io_put_bpf_filters`, `io_bpf_filter_clone`, and inline `io_uring_run_bpf_filters()`.
- Integration: compiled behavior depends on `CONFIG_IO_URING_BPF`; stubs either reject registration or no-op.
