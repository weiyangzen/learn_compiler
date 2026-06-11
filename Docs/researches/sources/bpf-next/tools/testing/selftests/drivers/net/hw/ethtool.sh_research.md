# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool.sh`
Purpose: link training/autonegotiation matrix test between two interfaces. Important helpers are the speed/advertisement encoders (`hex_speed_value_get`, `subset_of_common_speeds_get`, `speed_to_advertise_get`) and scenario tests for forced equal speeds, forced unequal speeds, mixed autoneg modes, subset advertisement, highest-speed selection, and incompatible advertised speeds. Risk/study note: most logic parses human-readable `ethtool` output and header-derived mode constants, so format drift is a maintenance hazard.
