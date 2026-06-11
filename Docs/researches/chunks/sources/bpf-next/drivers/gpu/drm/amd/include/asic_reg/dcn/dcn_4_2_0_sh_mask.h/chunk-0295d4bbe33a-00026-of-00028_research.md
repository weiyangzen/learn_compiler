## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2 register bitfield mask/shift header. It defines C preprocessor constants for register fields, with paired `__SHIFT` and `_MASK` macros used by driver code to pack, unpack, and update memory-mapped display hardware registers.

Important visible register groups:

- `MPCC_MCM2_*` and `MPCC_MCM3_*`: color-management blocks for MPCC instances 2 and 3.
  - Shaper LUT controls: `MPCC_MCM_SHAPER_CONTROL`, offsets/scales, LUT index/data, write-enable selection.
  - Shaper RAM A/B region tables: repeated `REGION_0_1` through `REGION_32_33` fields encode LUT offsets and segment counts.
  - 3D LUT controls: mode, size, index/data, 30-bit data path, read/write controls, output normalization, offsets/scales, fast-load status.
  - 1D LUT controls: mode/select/current state, LUT index/data/control, RAM A/B PWL start/end/slope/base/offset and region tables.
  - Gamut remap controls: first and second gamut remap coefficient format/mode plus matrix coefficient pairs `C11_C12` through `C33_C34`, with A/B banks.
  - Memory power control: force/disable/low-power/state fields for shaper, 3DLUT, and 1DLUT memories.

- `MPC_*`: MPC configuration/control fields.
  - Clock gating: `MPC_CLOCK_CONTROL`.
  - Reset: `MPC_SOFT_RESET`.
  - CRC control/result selection: `MPC_CRC_CTRL`, `MPC_CRC_SEL_CONTROL`, result registers for `A/R/G/B`.
  - Pending status: DPP, OPP, MPCC, and DWB update-pending fields.
  - VUPDATE lock set fields for sets 0-3.
  - HUBP 3DLUT fast-load config/bias-scale for HUBP0-3.
  - DWB mux selection/status.

- `HDMI_STREAM_ENC_*`: HDMI stream encoder controls.
  - Clock enable/source status fields.
  - Input mux source selection.
  - Clock ramp adjuster FIFO control/status fields.
  - Audio mux and APG clock enable.

- `HDMI_TB_ENC_*`: HDMI transport block encoder controls.
  - Encoder enable/reset/status.
  - Pixel format fields for deep color, pixel encoding, and DSC mode.
  - Packet controls for ACR, VBI packets, generic packets, and GC/AVMUTE.
  - The chunk ends mid-definition at `HDMI_TB_ENC_GENERIC_PACKET_CONTROL1__HDMI_GENERIC11_LINE_REFERENCE...`, so this source view is incomplete.

Dependencies are purely preprocessor-level: this header does not define functions or types and has no visible includes in the chunk. Its consumers are expected to combine these masks/shifts with register addresses from companion ASIC register headers and with DRM/AMD register access helpers.

Integration role: this file is ABI/binary-tooling-relevant because the constants encode exact hardware register layouts. Any incorrect mask, shift, or field name can cause wrong MMIO writes, broken display color programming, bad HDMI packet behavior, incorrect power gating, or misleading status reads.

Risks and study notes:

- The file is highly repetitive and likely generated from hardware register specs; manual edits are risky.
- Names distinguish MPCC instance (`MCM2`, `MCM3`), RAM bank (`RAMA`, `RAMB`), channel (`R/G/B`), and LUT type (`SHAPER`, `1DLUT`, `3DLUT`). Small naming mistakes can target the wrong hardware block.
- Many fields share identical masks across repeated region registers, e.g. LUT offset `0x000001FFL` / `0x01FF0000L` and segment count `0x00007000L` / `0x70000000L`.
- Several masks use full upper-half or full-register ranges such as `0xFFFF0000L`, `0xFFFFFFFFL`, and `0x80000000L`; signedness assumptions should be avoided in consuming code.
- The visible chunk starts and ends mid-file, so file guards, includes, generation comments, and later HDMI generic packet fields are not visible here.
