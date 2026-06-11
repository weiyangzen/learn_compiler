# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_kern.h

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_kern.h`
- Purpose/integration: main reusable sockmap/sockhash selftest program body; provides parser/verdict, sockops, and multiple `sk_msg` programs parameterized by `TEST_MAP_TYPE` and `SOCKMAP`.
- Key symbols/deps/risks: maps include `sock_map*`, `tls_sock_map`, and array knobs like `sock_apply_bytes`, `sock_bytes`, `sock_skb_opts`, `sock_redir_flags`; programs `bpf_prog1/2/3/4/6/8/9/10` cover redirect, data mutation, cork/apply-bytes, pull/push/pop. Heavily depends on helper semantics (`bpf_sk_redirect_*`, `bpf_msg_*`, `bpf_sock_*_update`); many behaviors are user-space configured via array maps, so invalid knob combinations can intentionally trigger drops or odd rewrites.
