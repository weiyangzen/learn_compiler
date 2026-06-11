# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_ktls.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_ktls.c`
- Purpose: tests interactions between sockmap/sockhash and kTLS sockets, including forbidden updates, basic offload, sk_msg cork/push/pop behavior, and buffer-pressure cases.
- Important symbols/configuration: `init_ktls_pairs()` enables `TCP_ULP="tls"` and configures `TLS_TX/TLS_RX`; `test_sockmap_ktls_update_fails_when_sock_has_ulp()` checks sockmap update rejection after ULP install; `test_sockmap_ktls_tx_*` exercises BPF-controlled message transforms via BSS fields like `cork_byte`, `push_start/end`, and `pop_start/end`.
- Dependencies: `test_sockmap_ktls.skel.h`, `test_skmsg_load_helpers.skel.h`, `<linux/tls.h>`, `sockmap_helpers.h`, and working kTLS support in the kernel.
- Integration role: regression coverage for the contract between socket redirection/maps and TLS-offloaded TCP sockets, especially around protocol replacement and sk_msg processing.
- Risks: environment-sensitive because kTLS and TLS socket options must be supported; some formatting helpers `fmt_test_name()` appear to use constant expressions incorrectly for family/map string selection, so the label text may not reflect actual parameters.
- Study notes: distinguish the “update fails when sock has ULP” safety tests from the later data-path tests, which intentionally combine sockmap policy and TLS data movement on already connected pairs.
