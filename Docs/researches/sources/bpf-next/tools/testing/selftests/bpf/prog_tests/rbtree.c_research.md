# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rbtree.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rbtree.c`
- Purpose: comprehensive host-side driver for rbtree helper tests: success cases, expected verifier/BTF failures, search behavior, and kptr-backed search.
- Key symbols/config: focused subtests execute named BPF programs (`rbtree_add_nodes`, `rbtree_first_and_remove`, `rbtree_api_release_aliasing`, etc.) via `bpf_prog_test_run_opts()` and inspect skeleton `data`; macros `BTF_FAIL_TEST`/`RUN_BTF_FAIL_TEST` generate negative-load tests.
- Dependencies/integration: multiple skeletons (`rbtree`, `rbtree_fail`, `rbtree_search`, `rbtree_search_kptr`, BTF-fail variants), packet fixture input, selftest subtest framework.
- Risks/study notes: good entry point for rbtree API surface; host assertions encode expected logical effects, but ordering/ownership rules are implemented in BPF and verifier behavior.
