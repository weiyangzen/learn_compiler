# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_ade_reg.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_ade_reg.h`
- Purpose: register/bitfield definitions for the Kirin ADE display engine, overlay/compositor, RDMA/clip/ctrans blocks, LDI output, and media-bus QoS.
- Important symbols/config: address generators for channel/overlay/ctrans/clip blocks; enums for framebuffer formats, channel IDs, overlays, alpha modes, LDI output/work modes, and QoS modes; `ade_update_bits()` helper.
- Dependencies: MMIO access and `BIT_ULL`/`MASK` macros.
- Integration role: hardware contract for the ADE CRTC/plane implementation.
- Risks/study notes: many offsets encode pipeline topology assumptions; understanding channel programming requires following offset enums like `RDMA_OFST`, `CLIP_OFST`, `OVLY_OFST`, `CTRAN_OFST`.
