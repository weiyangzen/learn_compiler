# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/summarization.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/summarization.c`
Exercises program-property summarization across helpers and subprogram calls. `main_changes*` programs test packet-data-changing behavior through `bpf_skb_pull_data()`, and `main_might_sleep*` test sleepability through `bpf_copy_from_user()` with `__arg_ctx`; the integration role is metadata inference for loaders/verifier rather than data processing.
