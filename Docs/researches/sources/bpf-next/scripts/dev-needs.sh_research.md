# Research: sources/bpf-next/scripts/dev-needs.sh

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dev-needs.sh`
- Purpose: inspects `/sys/devices` probe dependencies for one or more devices using BFS over supplier links and parent hierarchy.
- Important symbols/config: output mode is selected by aliasing `detail` to helpers like `detail_driver`, `detail_module`, `detail_graphviz`, `detail_tsort`; filters include `--allow-no-driver`, `--exclude-devlinks`, `--exclude-parents`.
- Dependencies/integration: must run on the target device with populated sysfs; reads `supplier:*`, `sync_state_only`, `driver`, `module`, `firmware_node`, `of_node`.
- Risks: shell uses arrays, `function`, and `alias`, so it effectively assumes `bash`-like semantics despite `/bin/sh` shebang; heavy reliance on `realpath`, `ls`, and sysfs naming can reduce portability.
- Study notes: `sync_state_only` links are deliberately skipped to avoid proxy dependencies and possible cycles; output dedup is done by sort/uniq rather than during traversal.
