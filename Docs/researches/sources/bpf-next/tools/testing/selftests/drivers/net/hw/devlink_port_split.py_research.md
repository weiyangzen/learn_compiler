# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/devlink_port_split.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/devlink_port_split.py`
Purpose: test devlink port split/unsplit behavior based on reported lane counts and splittability. Important symbols are `devlink_ports` (JSON discovery of physical ports), `get_max_lanes`, `get_split_ability`, `split`/`unsplit`, `exists_and_lanes`, and `validate_devlink_output`; integration is via direct `devlink -j` subprocess calls. Risk/study note: it assumes split child netdev names follow `<name>s<idx>` and treats any stderr as suspicious, both of which are tool/driver-fragile.
