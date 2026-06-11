# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/user_ringbuf_fail.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/user_ringbuf_fail.c`
Purpose: negative verifier coverage for `bpf_user_ringbuf_drain()` callback rules. Important symbols: `user_ringbuf`, `ringbuf`, numerous invalid callbacks (bad dynptr pointer arithmetic, write attempts, NULL context deref, illegal release of const dynptr, invalid return code, dynptr reinit). Dependencies/integration: every `?raw_tp` program is marked `__failure` with an expected verifier message. Risks/study: strong reference for dynptr ownership/immutability rules inside user-ringbuf drain callbacks.
