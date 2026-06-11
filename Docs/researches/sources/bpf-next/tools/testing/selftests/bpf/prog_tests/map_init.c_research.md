# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_init.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_init.c`
- Purpose: validates per-CPU map element initialization on slot reuse and exercises libbpf/kernel error reporting for invalid `bpf_map_create()` options.
- Important symbols/config: `test_pcpu_map_init()` and `test_pcpu_lru_map_init()` verify only the current CPU’s slot is initialized after BPF-side insertion into reused entries; `test_map_create_*` helpers assert exact failure log strings and `log_true_size`; `test_common_attr_padding()` checks `BPF_COMMON_ATTRS` padding rejection with `E2BIG`.
- Dependencies/integration: uses `test_map_init.skel.h`, dynamic map type/max-entry mutation, cgroup/tracepoint triggers, and map-create log options.
- Risks/study notes: split between runtime map semantics and API-validation semantics; failure-string checks are brittle but document expected libbpf preflight validation.
