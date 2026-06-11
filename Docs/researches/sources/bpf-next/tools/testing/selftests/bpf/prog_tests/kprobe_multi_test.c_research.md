# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kprobe_multi_test.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kprobe_multi_test.c`
Purpose: comprehensive coverage for kprobe_multi attach APIs, wildcard/symbol/address matching, error cases, session/cookie semantics, override behavior, duplicate-symbol resolution, and attach/detach benchmarking. Important symbols include `kprobe_multi_test_run()`, `test_link_api_*`, `test_attach_api_*`, `test_attach_api_fails()`, `test_session_*`, `test_unique_match()`, `test_attach_override()/test_override()`, and benchmark helpers using `bpf_get_ksyms()`/`bpf_get_addrs()`. Dependencies: several skeletons, kallsyms, libbpf internal helpers, `prctl`, and kernel test symbols `bpf_fentry_test*`. Risks/study notes: there appear to be swapped subtest names for `link_api_addrs`/`link_api_syms`; many checks are errno-contract tests, and session counters document overlapping wildcard+exact-match behavior.
