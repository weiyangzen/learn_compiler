# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_time_tai.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_time_tai.c`
- Purpose/integration: minimal TC test for `bpf_ktime_get_tai_ns()`.
- Key symbols/deps/risks: `time_tai()` stores one TAI timestamp in `skb->tstamp` and another split across `skb->cb[0..1]`. It validates helper availability and writeability of generic skb scratch fields, not packet forwarding logic.
