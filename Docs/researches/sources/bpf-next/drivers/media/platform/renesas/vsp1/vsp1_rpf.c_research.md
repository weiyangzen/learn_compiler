# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rpf.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rpf.c`
Implements the Read Pixel Formatter entity: stream config programs strides, input format/CSC/byte swap, Gen4 extended input packing, BRx placement, alpha mode, and per-frame/per-partition source addresses, including interlaced auto-field pre-command support. Dependencies are `vsp1_rwpf`, display lists, `vsp1_pipe`, and V4L2 subdev state; main risks are the complex address math, Gen3+ manual U/V plane swapping for 3-planar formats, and the interlaced pre-command path’s reliance on preallocated extended command layout per RPF index.
