# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/wq.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/wq.c`
- Purpose: exercises BPF workqueue support, both success/failure suites and a custom “map without BTF” verifier rejection.
- Important symbols/config: `serial_test_wq()` reruns a success case, attaches `wq` skeleton, invokes `test_syscall_array_sleepable`, waits briefly, then checks `bss->ok_sleepable`; `test_failure_map_no_btf()` reuses a plain ARRAY map FD for a skeleton map and expects a verifier log substring.
- Dependencies/integration: uses `wq.skel.h`, `wq_failures.skel.h`, program test-run APIs, verifier logs, and `bpf_map__reuse_fd()` to swap map backing.
- Risks/study notes: custom failure test is specifically about BTF availability for maps used with `bpf_wq`; the timer/workqueue success check is timing-sensitive but intentionally given extra slack.
