# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_ktls.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_ktls.c`
- Purpose/integration: focused `sk_msg` test for kTLS-related sockmap paths, with one policy-only program and one redirecting program.
- Key symbols/deps/risks: mutable globals (`cork_byte`, `push_start`, `push_end`, `apply_bytes`, `pop_start`, `pop_end`) directly steer helper calls; `prog_sk_policy_redir` always redirects to key `2` in `sock_map`. Helper return values from push/pop/cork are mostly ignored, so tests are about invocation path more than strict error handling.
