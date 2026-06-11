# Research: sources/bpf-next/drivers/interconnect/imx/imx8mq.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/imx8mq.c`
- Purpose: static topology and driver for i.MX8MQ.
- Important symbols/configuration: uses `bw_div = 4` adjustments, defines mixed display/video/USB/audio/ENET graph, and sets driver `.sync_state = icc_sync_state`.
- Dependencies/integration: uses `<dt-bindings/interconnect/imx8mq.h>` and shared `imx_icc_register`.
- Risks/study notes: unlike some sibling drivers, this one explicitly opts into the framework’s sync-state callback, which affects how boot-time initial bandwidth floors are cleared.
