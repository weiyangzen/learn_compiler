# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_extended_state.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_extended_state.sh`
Purpose: validate ethtool extended “Link detected” states/substates for missing partner, force-mode mismatch, and no-cable. Important helper `ethtool_ext_state()` extracts the parenthesized state text from `ethtool` output and the tests poll it with `busywait`; risk note: this is pure text parsing and depends on exact ethtool phrasing.
