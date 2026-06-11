# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_regs.h

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_regs.h`
Purpose: central hardware register/bitfield header for Rockchip VEPU2/VDPU2 blocks. It is effectively the software ABI to these VPU generations.

Important symbols/configuration: encoder definitions cover VP8/JPEG/H.264-related registers such as `VEPU_REG_JPEG_*`, `VEPU_REG_ENCODE_START`, endian control, AXI, interrupt bits, and many VP8 tuning fields. Decoder definitions cover generic control, H.264 list/reference/picture fields, VP8 filter/partition fields, buffer addresses, and interrupt/status bits. `AV1_SWREG` is not here; that lives in the VPU981 header.

Dependencies/integration: included by implementation files such as the JPEG encoder, Rockchip hardware-variant table, and any code using symbolic VEPU2/VDPU2 registers rather than local macros.

Risks/study notes: this header mixes several codec generations/modes in one namespace, so accidental cross-use is possible. A few macros appear typo-prone or duplicated (`BIRST` spellings, reused register addresses), so driver code must pair them carefully with the correct engine.
