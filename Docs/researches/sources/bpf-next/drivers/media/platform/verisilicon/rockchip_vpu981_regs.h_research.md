# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu981_regs.h

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu981_regs.h`
Purpose: register/bitfield descriptor header for the Rockchip VPU981 AV1 decoder and its post-processor.

Important symbols/configuration: `AV1_DEC_REG()` builds `struct hantro_reg` descriptors used throughout the AV1 driver. The header defines the control/status bitfields (`av1_dec_e`, `av1_skip_mode`, `av1_ref_frames`, etc.), per-segment/filter/reference fields, scaling/postproc knobs, timeout/bus configuration, and memory-mapped address slots such as `AV1_TILE_OUT_LU`, `AV1_REFERENCE_Y(i)`, `AV1_PROP_TABLE`, and `AV1_PP_OUT_*`.

Dependencies/integration: included by `rockchip_vpu981_hw_av1_dec.c` and `rockchip_vpu_hw.c`. It depends on `hantro.h` for `struct hantro_reg`.

Risks/study notes: this header is the hardware contract for the VPU981 path. Because most fields are encoded as `struct hantro_reg`, mistakes are less about raw offsets and more about choosing the wrong descriptor or width. Postproc and core decode registers share the same namespace, so sequencing matters.
