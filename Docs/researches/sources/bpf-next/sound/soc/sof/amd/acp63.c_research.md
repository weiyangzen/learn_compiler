# Research: sources/bpf-next/sound/soc/sof/amd/acp63.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp63.c`
- Purpose: ACP6.3/Phoenix platform-specific DAI exposure and ops initialization.
- Important symbols: `acp63_sof_dai[]` and `sof_acp63_ops_init()`.
- Dependencies: shared `sof_acp_common_ops`, ALSA DAI driver structures.
- Integration role: clones common AMD ops and substitutes a five-DAI table covering HS/BT/SP/DMIC/HS-virtual interfaces with rate/channel/format limits.
- Risks/study notes: functionality is declarative only; behavior still comes from common callbacks.
