# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/find_vma.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/find_vma.c`
Purpose: validates the `bpf_find_vma` helper behavior from perf-event/NMI and kprobe contexts, and ensures illegal writes to VMA/task state are rejected at load time. Important pieces are `test_and_reset_skel()`, `open_pe()`, `find_vma_pe_condition()`, and the two negative skeletons `find_vma_fail1/2`. Dependencies: perf events, `getpgid()` as a trigger, and three generated skeletons. Risks/study notes: expected return differs by context (`-EBUSY` under NMI vs `-ENOENT` for null address lookup), and the negative tests are verifier/load checks rather than runtime checks.
