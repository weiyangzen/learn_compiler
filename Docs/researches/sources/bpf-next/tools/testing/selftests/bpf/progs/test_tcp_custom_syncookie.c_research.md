# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.c`
- Purpose/integration: custom TCP syncookie implementation at TC ingress that synthesizes SYNACKs for SYNs and validates cookies on ACKs before assigning request sockets.
- Key symbols/deps/risks: `struct tcp_syncookie`, `tcp_load_headers`, `tcp_parse_options`, `tcp_prepare_cookie`, `tcp_handle_syn`, `tcp_handle_ack`, globals `handled_syn/handled_ack`, MSS tables, and siphash-based cookie encoding. This file is packet-rewrite heavy and deliberately test-specific: option parsing is bounded with `bpf_loop(40, ...)`, checksum validation is partial/commented for loopback nuance, and IPv6 cookie hashing uses only part of the address state.
