# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_urandom_usdt.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_urandom_usdt.c`
- Purpose/integration: USDT auto-attach test for executable and shared-library probes, with and without semaphore use.
- Key symbols/deps/risks: `urand_pid` gates counting; each `BPF_USDT` program atomically increments call counters and accumulated buffer-size sums. The important ABI surface is the `SEC("usdt/...")` provider/name spec and the typed USDT argument extraction.
