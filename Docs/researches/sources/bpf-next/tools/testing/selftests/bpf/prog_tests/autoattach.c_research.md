# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/autoattach.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/autoattach.c`
- Purpose: verifies program-level auto-attach toggling works inside a skeleton.
- Important symbols: `test_autoattach()`, `bpf_program__set_autoattach()`, `bpf_program__autoattach()`, `test_autoattach__attach()`.
- Dependencies/config: uses `test_autoattach.skel.h` and expects two programs with observable `bss` flags `prog1_called` and `prog2_called`.
- Integration role: checks that disabling auto-attach on `prog2` before skeleton attach suppresses execution while `prog1` still auto-attaches.
- Risks/study notes: this is a narrow behavioral test for libbpf skeleton attach policy, not verifier logic. It depends on whatever hook the BPF side uses being triggerable by `usleep(1)`.
