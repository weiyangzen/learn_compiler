# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/crypto_sanity.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/crypto_sanity.c`
- Purpose: validates skb crypto helpers by comparing BPF-encrypted/decrypted UDP payload handling against Linux AF_ALG `ecb(aes)` results. It configures a netns, sets up AF_ALG state, runs a setup program, attaches TC egress encrypt/decrypt filters, sends traffic, and compares `skel->bss->dst` against AF_ALG output.
- Dependencies/integration: uses `crypto_sanity.skel.h`, `crypto_basic.skel.h`, `network_helpers.h`, AF_ALG sockets, and TC hook APIs. Risks/study notes: depends on kernel crypto support, AF_ALG availability, and namespace tooling; side effects are carefully unwound but failures mid-sequence can leave partial state until cleanup.
