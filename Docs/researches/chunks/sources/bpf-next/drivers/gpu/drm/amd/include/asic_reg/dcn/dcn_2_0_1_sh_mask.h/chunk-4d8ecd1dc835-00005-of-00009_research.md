## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h` (chunk)

This chunk is a register bitfield definition header: it exposes `__SHIFT` and `*_MASK` macros for DCN 2.0.1 display/color hardware blocks. It is data-only, with no executable logic, and is clearly structured around hardware `addressBlock` groups. The visible portion covers color-management (`CM3_*`), multi-plane composition (`MPCC*`, `MPC_*`), and per-MPCC output-gamma (`MPCC_OGAM*`) programming surfaces.

Important symbols/configuration:
- `CM3_*` macros describe color pipeline control and LUT programming fields:
  - Blend gamma RAM B region layout: `CM3_CM_BLNDGAM_RAMB_REGION_*`, start/end control, per-region LUT offsets, segment counts.
  - Shaper controls: `CM3_CM_SHAPER_CONTROL`, `CM3_CM_SHAPER_OFFSET_*`, `CM3_CM_SHAPER_SCALE_*`, `CM3_CM_SHAPER_LUT_*`, plus `RAMA` and `RAMB` region programming.
  - 3D LUT controls: `CM3_CM_3DLUT_MODE`, `CM3_CM_3DLUT_INDEX`, `CM3_CM_3DLUT_DATA`, `CM3_CM_3DLUT_READ_WRITE_CONTROL`, output normalization/offset registers.
  - Power/status and format toggles: `CM3_CM_MEM_PWR_CTRL`, `CM3_CM_MEM_PWR_CTRL2`, `CM3_CM_MEM_PWR_STATUS*`, `CM3_CM_COEF_FORMAT`, `CM3_CM_DEALPHA`, `CM3_CM_HDR_MULT_COEF`.
- `MPCC0_` through `MPCC4_` blocks are near-identical per-compositor-instance definitions:
  - source selection: `*_TOP_SEL`, `*_BOT_SEL`, `*_OPP_ID`
  - blending/state: `*_CONTROL`, `*_SM_CONTROL`, `*_UPDATE_LOCK_SEL`
  - gains/background: `*_TOP_GAIN`, `*_BOT_GAIN_*`, `*_BG_*`
  - status/power: `*_MEM_PWR_CTRL`, `*_STALL_STATUS`, `*_STATUS`
- `MPC_*` config block defines shared compositor/output routing:
  - resets/clocks: `MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`
  - background and stall behavior: `MPC_BYPASS_BG_*`, `MPC_STALL_GRACE_WINDOW`
  - lock-set registers: `ADR_*_VUPDATE_LOCK_SET*`, `CFG_VUPDATE_LOCK_SET*`, `CUR_VUPDATE_LOCK_SET*`
  - output mux/denorm control for at least `OUT0` and `OUT1`: `MPC_OUT*_MUX`, `MPC_OUT*_DENORM_*`
- `MPCC_OGAM0_`, `MPCC_OGAM1_`, `MPCC_OGAM2_` provide per-output gamma LUT programming with the same repeated structure:
  - mode/index/data/RAM control
  - `RAMA` and `RAMB` start/slope/end control
  - region tables `REGION_0_1` through `REGION_32_33`

Dependencies and integration role:
- This header depends only on the C preprocessor, but semantically depends on companion register-address headers and code that packs/unpacks fields using these `SHIFT`/`MASK` constants.
- The `addressBlock` comments show the integration boundary: these macros map directly onto hardware register blocks for the display compositor and color pipeline.
- Repetition across MPCC instances and OGAM instances suggests generated ABI-like content; downstream code likely treats these names as stable hardware contract definitions.

Risks:
- High copy/paste/generated-content risk: the file is extremely repetitive, so manual edits can easily introduce silent mask/shift mismatches.
- Bit-widths vary subtly between similar registers, for example some end-base masks are `0x3FFF0000L` while others are `0xFFFF0000L`; consumers must not assume uniform field widths.
- Power-control/status fields (`*_MEM_PWR_*`) imply sequencing sensitivity; incorrect programming order in consuming code could hit disabled-memory paths.
- Lock/status/error bits (`*_UPDATE_LOCK_*`, `*_STALL_STATUS`, `*_STATUS`) indicate synchronization hazards around live register updates.
- This chunk ends mid-definition in `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21`, so the visible view is incomplete.

Study notes:
- Treat this as a hardware schema, not algorithmic code.
- The clearest way to study it is by block family:
  1. `CM3_*` = color transform, shaper, blend gamma, 3D LUT.
  2. `MPCCx_*` = per-plane compositor instances.
  3. `MPC_*` = shared compositor routing/output control.
  4. `MPCC_OGAMx_*` = per-compositor output gamma LUTs.
- Repeated `REGION_n_m` macros encode piecewise LUT segmentation: each register usually packs two regions, each with LUT offset and segment-count fields.
- For any consumer code review, verify three things first: correct register family, correct instance number, and exact mask width before shifting/writing.
