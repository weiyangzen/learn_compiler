# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_iter_setsockopt_unix.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_iter_setsockopt_unix.c`
- Purpose: iterator-based `setsockopt`/`getsockopt` test for AF_UNIX sockets.
- Important symbols: `create_unix_socket()`, `test_sndbuf()`, `test_bpf_iter_setsockopt_unix()`. The BPF side writes expected `SO_SNDBUF` results into `data`/`bss`.
- Dependencies/config: uses abstract UNIX socket binding (`sun_path = ""`) and `bpf_iter_setsockopt_unix.skel.h`.
- Integration role: complements the TCP iterator test with a simpler Unix-domain case and validates BPF-modified send-buffer semantics across a small matrix (`NR_CASES = 5`).
- Risks/study notes: the test hinges on kernel socket-option doubling/normalization behavior, so the BPF and userspace expectations must match exactly.
