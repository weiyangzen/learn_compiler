# Research: sources/bpf-next/include/linux/platform_data/xtalk-bridge.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/xtalk-bridge.h`
Purpose: SGI Xtalk bridge platform resources/topology. Key symbols: `struct xtalk_bridge_platform_data` with memory/IO resources, bridge/intr addresses, offsets, `nasid`, and `masterwid`. Integration role is exposing bridge windows and NUMA/topology identity to the driver. Risks/study: architecture-specific resource offsets are central.
