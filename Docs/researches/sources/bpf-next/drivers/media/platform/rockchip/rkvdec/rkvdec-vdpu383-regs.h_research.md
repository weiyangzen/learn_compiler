# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-regs.h

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-regs.h`
- Purpose: register description for VDPU383’s common block, address blocks, codec-parameter block, and separate link control/status registers.
- Important symbols: offset macros `VDPU383_OFFSET_*`, timeout and link-control macros, `struct vdpu383_regs_common`, `struct vdpu383_regs_common_addr`, `struct vdpu383_regs_h26x_params`, `struct vdpu383_regs_h26x_addr`, and the top-level `struct vdpu383_regs_h26x`.
- Dependencies/integration: H.264 and HEVC VDPU383 backends fill these structs; the core IRQ handler also uses the link interrupt definitions here.
- Risks/study notes: the header guard macro is spelled `_RKVDEC_VDPU838_REGS_H_` even though the file is VDPU383; it is self-consistent in this file, but the typo is a good anchor when grepping. `reg140_162_rcb_info[11]` provides one more slot than the visible VDPU383 variant uses.
