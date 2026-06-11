# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/profiler.h

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler.h`
Purpose: shared ABI/data-layout header for the profiler programs. It defines payload size constants, event enums, variable-length payload carrier structs (`var_exec_data_t`, `var_kill_data_t`, etc.), runtime config struct `profiler_config_struct`, and per-function stats enums/types. Study note: this is the userspace/BPF contract surface, so field ordering and maximum lengths are the high-sensitivity parts.
