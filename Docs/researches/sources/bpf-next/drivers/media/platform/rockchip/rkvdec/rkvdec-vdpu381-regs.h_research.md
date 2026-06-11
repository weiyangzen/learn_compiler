# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-regs.h

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-regs.h`
- Purpose: packed register description for VDPU381, split into common, codec-parameter, common-address, codec-address, and high-POC blocks.
- Important symbols: offset macros (`OFFSET_*`), mode constants `VDPU381_MODE_*`, timeout constants, linkless start/status register macros, and packed register structs such as `rkvdec_vdpu381_regs_common`, `rkvdec_vdpu381_regs_common_addr`, `rkvdec_vdpu381_regs_h264_params`, `rkvdec_vdpu381_regs_hevc_params`.
- Dependencies/integration: filled by `rkvdec-vdpu381-h264.c` and `rkvdec-vdpu381-hevc.c`, then copied into MMIO windows with `rkvdec_memcpy_toio()`.
- Risks/study notes: `rcb_base[10]` matches the VDPU381 variant’s 10 RCB sizing entries; as with other register headers, field order, widths, and packing are effectively part of the hardware ABI.
