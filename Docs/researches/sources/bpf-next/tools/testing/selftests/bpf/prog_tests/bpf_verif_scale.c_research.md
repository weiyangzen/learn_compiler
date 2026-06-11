# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_verif_scale.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_verif_scale.c`
- Purpose: scale/regression harness for verifier performance and acceptance across large or loop-heavy BPF objects.
- Important symbols: `check_load()`, `scale_test()`, and many tiny wrappers like `test_verif_scale_pyperf600()`, `test_verif_scale_loop3_fail()`, `test_verif_scale_strobemeta()`.
- Dependencies/config: opens prebuilt `.bpf.o` files by name, sets explicit program type and flags, and optionally enables debug logging through a custom `libbpf_debug_print()` when `env.verifier_stats` is enabled.
- Integration role: isolates object loading cost/acceptance from runtime behavior; each wrapper encodes which object/type combinations should pass or fail.
- Risks/study notes: this file says almost nothing about individual program contents; its value is the expected verifier outcome matrix. The debug printer is narrowly filtering verifier-log output.
