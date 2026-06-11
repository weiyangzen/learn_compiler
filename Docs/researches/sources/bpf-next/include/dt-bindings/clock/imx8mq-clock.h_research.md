# Research: sources/bpf-next/include/dt-bindings/clock/imx8mq-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx8mq-clock.h`
i.MX8MQ enumerates ANAMIX PLL internals, many CCM roots, CCGR roots, display/CSI/DSI clocks, and monitoring clocks up to `IMX8MQ_CLK_END`. The namespace includes visible numbering gaps and late-added IDs, which is normal ABI preservation; study it as a history-bearing flat enum where insertion order no longer matches conceptual hierarchy.
