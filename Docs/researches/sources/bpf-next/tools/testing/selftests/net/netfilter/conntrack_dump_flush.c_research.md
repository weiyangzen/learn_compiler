# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_dump_flush.c

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_dump_flush.c`
Purpose: libmnl/kselftest harness for conntrack zone filtering, dumping, and flushing over netlink. Important symbols are tuple builders for v4/v6, `conntrack_data_generate_*`, `conntracK_count_zone()`, `conntrack_flush_zone()`, and fixture setup that seeds multiple zones including default zone. Dependencies: `libmnl`, `NETLINK_NETFILTER`, conntrack zone support, `kselftest_harness.h`. Risks/study notes: setup treats extra matching entries as “kernel does not support filtering by zone” and skips; there are minor unused locals and the function name typo `conntracK_count_zone`, but behavior is clear.
