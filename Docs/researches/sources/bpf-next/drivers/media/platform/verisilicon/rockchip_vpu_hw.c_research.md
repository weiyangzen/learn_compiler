# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu_hw.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu_hw.c`
Purpose: SoC integration layer for Rockchip/VeriSilicon Hantro variants. It declares supported pixel/codec formats, IRQ handlers, reset/init helpers, codec-op tables, clock names, and final `struct hantro_variant` instances.

Important symbols/configuration: the format tables (`rockchip_vpu_enc_fmts`, `*_dec_fmts`, `*_postproc_fmts`) define user-visible V4L2 capabilities, frame-size limits, and special flags like `match_depth`, `postprocessed`, `header_size`, and `max_depth`. IRQ handlers convert hardware interrupt bits into `VB2_BUF_STATE_DONE/ERROR` and clear/register-reset the engine. Reset helpers differ per block (`rk3066_vpu_dec_reset`, `rockchip_vpu2_dec_reset`, encoder resets). Codec-op tables bind modes to concrete `run/reset/init/exit/done` callbacks for each generation. Variant structs (`rk3036_vpu_variant`, `rk3399_vpu_variant`, `rk3588_vpu981_variant`, etc.) are the integration outputs consumed elsewhere.

Dependencies/integration: depends on generic Hantro core types, G1/H1/VPU2/VPU981 register headers, and all codec-specific run functions seen in sibling files. This file is the bridge from platform probe/match data to codec execution.

Risks/study notes: capability exposure is policy-heavy; e.g. RK3399 intentionally omits H.264 decode despite codec ops existing. Variant tables must keep format lists, codec bitmasks, IRQ topology, and callbacks aligned. The VPU981 path is decode-only and uses different register semantics than older blocks.
