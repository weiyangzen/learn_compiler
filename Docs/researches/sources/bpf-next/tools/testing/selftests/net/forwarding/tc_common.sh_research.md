# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_common.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_common.sh`
Purpose: tiny helper library for waiting on tc rule hit counters.

Important symbols/configuration: `TC_HIT_TIMEOUT` is configurable; `tc_check_packets`, `tc_check_at_least_x_packets`, and `tc_check_packets_hitting` all wrap `busywait ... tc_rule_handle_stats_get`.

Dependencies: assumes `busywait`, `until_counter_is`, and `tc_rule_handle_stats_get` from `lib.sh`.

Integration role: standardizes asynchronous tc hit checking across many forwarding selftests.

Risks/study notes: all users inherit polling-based timing sensitivity from this file; if counters update slowly in hardware, `TC_HIT_TIMEOUT` tuning matters.
