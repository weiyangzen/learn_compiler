# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.h`
- Purpose: declares the per-context VPU instance state and RPC entry points.
- Important symbols: `struct mtk_mdp_vpu` stores platform device, firmware instance address, failure status, and mapped `mdp_process_vsi *`.
- Dependencies: `mtk_mdp_ipi.h` for the shared structure type.
- Integration role: embedded in `struct mtk_mdp_ctx` as the firmware-offload handle.
- Risks: no lifetime annotations; caller must ensure `vsi` is valid after init ack only.
- Study notes: `failure` is an out-of-band status latch updated by the IPI handler.
