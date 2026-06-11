# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uds.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uds.h`
Header for the UDS entity, exposing the `scale_alpha` policy bit, pad IDs, creation helper, and the alpha-programming helper used by pipeline code. Study note: the only explicit mutable policy here is whether alpha is scaled, which is decided upstream by pipeline setup based on BRx presence and input format alpha capability.
