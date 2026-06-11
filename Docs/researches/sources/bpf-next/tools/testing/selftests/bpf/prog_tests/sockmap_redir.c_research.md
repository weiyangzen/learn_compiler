# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_redir.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_redir.c`
- Purpose: matrix test for sockmap/sockhash redirection across protocol families, program types (`sk_msg`, `sk_skb`), and ingress/egress directions, including supported and intentionally unsupported combinations.
- Important symbols: `is_redir_supported()` encodes the compatibility matrix by string-prefix matching socket kinds; `test_send_redir_recv()` is the main execution path; `handle_unsupported()` validates drop/pass counters and queue state when redirection should not succeed.
- Dependencies: `sockmap_helpers.h` for socket-pair setup and timeout I/O, `test_sockmap_redir.skel.h` for verdict programs and maps, libbpf attach APIs, and `socket_kind_to_str()` classification.
- Integration role: attaches one redirect program per run to the “input” map, populates “input/output/verdict” maps, then drives intra-proto and cross-proto traffic to confirm runtime behavior.
- Risks/study notes: support classification is hardcoded in userspace, so kernel behavior changes require updating this file; AF_VSOCK has an explicit race workaround (`UNSUPPORTED_RACY_VERD`); the OOB path is only exercised for Unix stream sockets because TCP OOB is commented as known broken.
