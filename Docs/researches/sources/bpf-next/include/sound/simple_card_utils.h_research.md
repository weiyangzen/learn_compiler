# Research: sources/bpf-next/include/sound/simple_card_utils.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/simple_card_utils.h`
- Purpose: main helper header for simple-card and graph-card style machine drivers.
- Important symbols/config: core structs are `simple_util_dai`, `simple_util_data`, `simple_util_jack`, `simple_util_priv`, and `link_info`; there are many array/iterator macros for traversing CPUs/codecs/platforms/codec_conf; parse/init/runtime APIs cover DAI format, clocks, TDM, routing/widgets/pin-switches, jacks, convert parameters, graph parsing, startup/shutdown/hw_params, and removal; DEBUG-only helpers dump parsed topology.
- Dependencies/integration/risk: depends on clocks, DT graph data, GPIOs, and ASoC card/link objects; it is the infrastructure behind many low-code machine drivers. Risks are index arithmetic and ownership complexity, especially because `simple_util_priv` aggregates cards, links, DAIs, codec conf, aux jacks, and parsed properties into parallel arrays.
