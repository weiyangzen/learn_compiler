# Research: sources/bpf-next/include/linux/platform_data/omapdss.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/omapdss.h`
Purpose: OMAP DSS board-data header. Key symbols: `enum omapdss_version` and `struct omap_dss_board_info` with DSI pad enable/disable and minimum bus-throughput callback. Integration role is giving DSS/display code SoC versioning plus board hooks for DSI lane pads and bandwidth constraints. Risks/study: version enum spans silicon revisions, so consumers likely branch on subtle hardware differences.
