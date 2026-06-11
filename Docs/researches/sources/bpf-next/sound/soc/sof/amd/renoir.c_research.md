# Research: sources/bpf-next/sound/soc/sof/amd/renoir.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/renoir.c`
- Purpose: Renoir-specific DAI table and ops initializer.
- Important symbols: `renoir_sof_dai[]`, `sof_renoir_ops_init()`.
- Dependencies: shared AMD common ops.
- Integration role: defines a smaller four-DAI layout (BT/SP/DMIC/SP-virtual) than later generations.
- Risks/study notes: channel/rate caps are policy here; all transport/runtime behavior remains shared.
