# Research: sources/bpf-next/drivers/net/wireguard/selftest/counter.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/selftest/counter.c`
Purpose: `DEBUG`-only replay-counter selftest for `counter_validate()`. Important content: exhaustive fixed cases around window edges and `REJECT_AFTER_MESSAGES`.
Dependencies/integration: directly exercises receive-path replay logic. Study notes: useful as executable specification of RFC6479-style bitmap acceptance rules.
