# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_cookie.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_cookie.c`
- Purpose: verifies cookie propagation across many attachment types: kprobe, kprobe_multi, uprobe, uprobe_multi, tracepoint, perf event, trampoline/fentry/fexit/fmod_ret, LSM, tp_btf, and raw tracepoint.
- Important symbols: `kprobe_subtest()`, `uprobe_subtest()`, `tp_subtest()`, `pe_subtest()`, `tracing_subtest()`, `lsm_subtest()`, `tp_btf_subtest()`, `raw_tp_subtest()`, plus `verify_tracing_link_info()` and `verify_raw_tp_link_info()`.
- Dependencies/config: heavy libbpf API coverage, multiple skeletons (`test_bpf_cookie`, `kprobe_multi`, `uprobe_multi`), kallsyms loading, `env.has_testmod`, `stack_mprotect()`, perf event syscalls, and local helper functions declared from another test TU.
- Integration role: this is a cross-API ABI test for per-link cookie storage, retrieval, and execution-time visibility. It also exercises both low-level fd-based link creation and high-level libbpf attach helpers.
- Risks/study notes: very environment-dependent. Some subtests need test modules, specific hooks, or kernel features. A few checks validate link-info UAPI layout, so struct field regressions surface here quickly.
