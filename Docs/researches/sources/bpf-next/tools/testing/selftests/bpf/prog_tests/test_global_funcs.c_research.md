# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_global_funcs.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_global_funcs.c`
- Purpose: aggregates many global-function BPF selftests and adds a focused check for BTF ctx-argument rewriting metadata.
- Key symbols: `RUN_TESTS(test_global_func1..17, deep_stack, ctx_args)`; `subtest_ctx_arg_rewrite()` inspects `bpf_prog_info.func_info` and object BTF; `check_ctx_arg_type()` validates rewritten parameters become `PTR -> STRUCT bpf_perf_event_data`.
- Execution path: skips the rewrite subtest if kernel BTF exposes native `bpf_subprog_arg_info` support, otherwise loads `arg_tag_ctx_perf`, fetches func info via `bpf_prog_get_info_by_fd()`, loads object BTF by `info.btf_id`, and checks subprogram prototypes by name.
- Dependencies/integration: depends on internal libbpf/BTF helpers (`libbpf_internal.h`, `btf_helpers.h`) and on skeletons generated for each companion BPF object.
- Risks/study notes: this is metadata-focused, not behavioral; it is sensitive to evolving kernel BTF formats and explicit name matching of subprograms.
