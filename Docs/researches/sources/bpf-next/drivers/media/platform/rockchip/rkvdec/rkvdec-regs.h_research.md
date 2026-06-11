# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-regs.h

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-regs.h`
- Purpose: register map and packed register-layout structs for the older/common RKVDEC block, especially the VP9 path and shared interrupt/common registers.
- Important symbols: `RKVDEC_REG_INTERRUPT`, interrupt/status bit macros, mode constants `RKVDEC_MODE_{HEVC,H264,VP9}`, and packed structs `rkvdec_common_regs`, `rkvdec_h26x_regs`, `rkvdec_vp9_regs`, wrapped by `struct rkvdec_regs`.
- Dependencies/integration: included by `rkvdec-vp9.c` and the core driver; `rkvdec_vp9.c` fills these structs in memory and bulk-writes them with `rkvdec_memcpy_toio()`.
- Risks/study notes: this file is ABI-sensitive hardware description code; packed bitfields assume the kernel/compiler layout matches hardware expectations, so changes here are high risk even if they look cosmetic.
