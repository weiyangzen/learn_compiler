# Research: sources/bpf-next/sound/soc/sof/amd/acp70.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp70.c`
- Purpose: ACP7.0/7.1 platform-specific DAI exposure and ops initialization.
- Important symbols: `acp70_sof_dai[]` and `sof_acp70_ops_init()`.
- Dependencies: shared AMD common ops.
- Integration role: same pattern as ACP6.3, providing generation-specific DAI registration for PCI ACP70/71/72 devices.
- Risks/study notes: DAI table is nearly identical to ACP6.3, so actual generation differences are mostly in chip descriptors and core ACP logic.
