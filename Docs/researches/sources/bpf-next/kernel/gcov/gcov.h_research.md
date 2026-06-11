# Research: sources/bpf-next/kernel/gcov/gcov.h

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/gcov/gcov.h`
Shared gcov abstraction layer: defines gcda constants (`GCOV_DATA_MAGIC`, tags), `gcov_type`, opaque `struct gcov_info`, the generic accessor/control API (`gcov_info_*`, `convert_to_gcda()`, `gcov_event()`, dup/add/reset/free), and link metadata via `struct gcov_link`. This header decouples generic consumers from compiler-specific `gcov_info` layouts, which is why no direct field access appears outside backend files. Risk/study note: every backend must faithfully implement this contract or generic fs/event code will silently mis-handle profiling data.
