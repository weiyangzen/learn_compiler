# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_select_reuseport_kern.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_select_reuseport_kern.c`
Comprehensive `sk_reuseport` selector test that inspects skb data, loads a command payload, optionally overrides the selected index through a side map, and records outcome/result metadata. Important symbols are `outer_map`, `result_map`, `tmp_index_ovr_map`, `data_check_map`, the `GOTO_DONE` macro, and `_select_by_skb_data()`. It integrates as a high-detail reuseport selection selftest; the main study note is how it handles TCP vs UDP payload extraction and records exact failure lines.
