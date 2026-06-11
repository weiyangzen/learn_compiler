# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_iif.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_iif.c`
This is the new IIF (ISP Interface) entity: a very thin subdevice that advertises grayscale/metadata sink formats and only writes `VI6_IIF_CTRL` at stream configuration. Integration is via `VSP1_HAS_IIF` and VSPX single-shot pipelines, and the biggest visible risk is pad semantics: the entity is created with 3 pads but uses generic 1-source-last helpers while the header names pad 2 as `VSPX_IIF_SINK_PAD_CONFIG`, so source/sink indexing deserves close verification.
