# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt.c`
- Purpose: table-driven verifier and runtime test suite for cgroup sockopt BPF programs, covering load-time access rules, attach constraints, context field mutability, retval semantics, and syscall vs `io_uring` behavior.
- Important symbols: large `tests[]` array embeds raw BPF instruction streams plus expected syscall outcomes; `load_prog()` loads instruction arrays with `expected_attach_type`; `run_test()` executes set/get sockopt operations and validates errno/returned bytes.
- Dependencies: libbpf low-level loading, `mini_liburing`, `cgroup_helpers.h`, raw `struct bpf_sockopt` layout offsets, and a joined cgroup from `test__join_cgroup("/sockopt")`.
- Integration role: central conformance harness for the cgroup sockopt ABI, exercising both classic attach and `bpf_link_create()` attachment paths, and optionally `io_uring` command submission.
- Risks/study notes: `run_test()` mutates `test->set_optlen/get_optlen` when sizes exceed `PAGE_SIZE`, so repeated invocations rely on that transformed state; many cases validate subtle verifier policy rather than socket behavior; coverage is intentionally low-level and brittle to verifier log or ABI rule changes.
