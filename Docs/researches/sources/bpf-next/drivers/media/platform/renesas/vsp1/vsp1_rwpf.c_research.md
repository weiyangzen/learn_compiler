# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rwpf.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rwpf.c`
Shared V4L2 subdev pad/control implementation for RPF/WPF blocks: it enumerates mbus codes, constrains source vs sink formats, propagates colorspace/crop, and installs the common alpha-component control. Integration role is to present RWPF entities as media subdevices sitting between video nodes and the internal pipeline; study the RGB/YUV-only conversion rule, HSV isolation, and YUV crop alignment logic, especially the explicit note that invalid odd-sized sink formats are expected to fail later at link validation rather than here.
