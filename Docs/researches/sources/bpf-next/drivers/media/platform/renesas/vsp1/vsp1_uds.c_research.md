# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uds.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uds.c`
Implements the up/down scaler with local scaling math (`uds_output_size`, limits, passband width, approximate ratio computation), pad negotiation, stream programming, partition clip programming, and alpha-value injection via `vsp1_uds_set_alpha()`. Integration is tight with pipeline alpha propagation and partition slicing; the big visible risk is the `uds_compute_ratio()` “TODO approximation”, which means sizing and filter decisions are knowingly approximate rather than exact hardware-derived math.
