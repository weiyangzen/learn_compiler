# Research: sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-reg.h

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/cdn-dp-reg.h`
- Purpose: register, mailbox opcode, bitfield, and exported helper declarations for the Cadence DP block.
- Important symbols: APB/mailbox offsets, stream/audio/aux register addresses, firmware opcodes (`DPTX_*`, `GENERAL_*`), link/audio constants (`CDN_DP_MAX_LINK_RATE`, `AUDIO_PACK_EN`, `LANE_MAPPING_*`), exported function prototypes.
- Integration role: defines the hardware/software ABI used by `cdn-dp-reg.c` and referenced by `cdn-dp-core.c`.
- Dependencies: Linux `BIT()`/`GENMASK()` and DP bandwidth codes.
- Risks: correctness depends on these magic values matching the Cadence firmware interface exactly; there is little type safety around opcode/message composition.
- Study notes: separate namespaces matter here: some addresses are direct MMIO, others are “need access by mailbox” and must not be written directly.
