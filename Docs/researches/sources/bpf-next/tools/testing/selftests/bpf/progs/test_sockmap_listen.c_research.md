# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_listen.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_listen.c`
- Purpose/integration: exercises listen-socket behavior across `sk_skb`, `sk_msg`, and `sk_reuseport` redirect/select helpers for both sockmap and sockhash.
- Key symbols/deps/risks: globals `test_sockmap` and `test_ingress` switch map type and ingress flag; `verdict_map` counts outcomes by return code, `parser_map` can override parser return. Programs are intentionally generic but stateful, so user space must seed maps and toggle globals consistently.
