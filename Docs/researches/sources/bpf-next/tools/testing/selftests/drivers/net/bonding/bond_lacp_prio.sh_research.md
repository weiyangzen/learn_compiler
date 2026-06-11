# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_lacp_prio.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_lacp_prio.sh`
Purpose: check per-port `actor_port_prio` support and aggregator reselection in 802.3ad across one client bond and two switch-side bonds. Important helpers are `setup_links()`, `test_port_prio_setting()`, and `test_agg_reselect()`, which read `ip -d -j` JSON with `cmd_jq` and intentionally flap links to force reselection. Risk/study note: correctness depends on short sleeps and on kernel JSON fields such as `ad_aggregator_id`.
