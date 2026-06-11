# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_regs.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_regs.h`
Hardware ABI header for Renesas VSP1: it maps register offsets, bitfields, routing node IDs, and hardware format IDs consumed by nearly every VSP1 implementation file. This file is integration-critical because driver logic writes these constants into display lists and MMIO; study suspicious definitions such as `VI6_BRU_INCTRL_DnON` referencing `n` without a parameter and the negative `VI6_LIF_OFFSET`, both of which demand careful call-site usage.
