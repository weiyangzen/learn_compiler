# Research: sources/bpf-next/tools/testing/selftests/net/lib/ksft.h

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/ksft.h`
Tiny C-side synchronization shim for multi-process selftests: `ksft_ready()` writes `"ready\n"` to `KSFT_READY_FD` or stdout, and `ksft_wait()` blocks on `KSFT_WAIT_FD` or stdin. It depends only on libc I/O and environment variables, and integrates with the Python `utils.cmd/bkg` helpers that create pipes and set those env vars for child processes. Risks are minimal but include silent misuse if the provided FD env vars parse to zero or point at invalid descriptors. Study note: this is a control-plane helper, not an assertion framework.
