# Research: sources/bpf-next/tools/testing/selftests/net/sk_so_peek_off.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/sk_so_peek_off.c`
- Purpose: validates `SO_PEEK_OFF` support and semantics for TCP and UDP over IPv4 and IPv6.
- Important symbols/configuration: `sk_peek_offset_probe()` checks option availability; `sk_peek_offset_test()` creates a connected pair, sets/gets the offset, peeks one byte at a time, checks auto-advancement, then flushes with `MSG_TRUNC` and expects offset reset.
- Dependencies/integration: uses `kselftest.h` status codes and `ksft_perror`; covers both availability probing and behavioral verification.
- Risks/study notes: requires kernel support across all protocol/family combinations to return full pass; buffer/offset expectations are exact and encode the ABI contract for `MSG_PEEK` statefulness.
