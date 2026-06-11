# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func_ctx_args.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func_ctx_args.c`
Context-argument typing matrix for global subprograms across kprobe, raw tracepoint, raw tracepoint writable, and perf event program types. Important pieces are the `__arg_ctx` tag, architecture-specific `bpf_user_pt_regs_t` handling, and helper subprograms like `subprog_ctx_tag()` and `subprog_multi_ctx_tags()`. It integrates as verifier support for context-typed global subprograms; study the s390-specific comment because it explains why typedef/backward-compatible forms exist.
