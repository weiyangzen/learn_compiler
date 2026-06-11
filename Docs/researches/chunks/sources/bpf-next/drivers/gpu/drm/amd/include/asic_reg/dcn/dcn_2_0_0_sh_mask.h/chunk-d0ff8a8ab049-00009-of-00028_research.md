## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 2.0 display hardware. It defines `#define` constants for register field `__SHIFT` and `__MASK` values only; there is no executable logic here. The visible portion covers several display-pipeline blocks and multiple hardware instances, mainly DPP/DSCL/CM/CNVC/perfmon programming for display pipe 2 and 3.

**Purpose**
- Provide compile-time bit positions and masks for programming MMIO registers in the AMD DRM display pipeline.
- Support read/modify/write code elsewhere by separating register addresses from field encodings.
- Encode repeated per-instance register layouts such as `DSCL2_*` vs `DSCL3_*`, `CM2_*` vs `CM3_*`.

**Important symbols and configuration areas**
- `DSCL2_*`, `DSCL3_*`: scaler/output buffer controls, especially `*_DSCL_MEM_PWR_CTRL`, `*_DSCL_MEM_PWR_STATUS`, `*_OBUF_CONTROL`, `*_OBUF_MEM_PWR_CTRL`. These govern memory power gating, line-buffer partitions, scaling coefficients, overscan, recout/mpc sizing, and filter/tap configuration.
- `CM2_*`, `CM3_*`: color-management pipeline fields.
  - ICSC and gamut remap matrices: `CM*_CM_ICSC_*`, `CM*_CM_GAMUT_REMAP_*`.
  - Degamma/blend-gamma/shaper/3D LUT programming: `CM*_CM_DGAM_*`, `CM*_CM_BLNDGAM_*`, `CM*_CM_SHAPER_*`, `CM*_CM_3DLUT_*`.
  - Memory power controls/status for CM subblocks: `CM*_CM_MEM_PWR_CTRL*`, `CM*_CM_MEM_PWR_STATUS*`.
- `DC_PERFMON15_*`: performance counter and monitor control/state fields, including event selection, counter modes, interrupt bits, and high/low counter value access.
- `DPP_TOP3_*`: top-level DPP3 clock gating, soft reset, CRC capture, and host read throttling.
- `CNVC_CFG3_*`: format conversion, float bias/scale, clamping, alpha enable, color keying, and alpha LUT fields.
- `CNVC_CUR3_*`: cursor enable/mode/color/scale-bias for cursor plane 0.
- Naming convention is consistent: each field has paired `__SHIFT` and `__MASK`, and multiword packed registers expose multiple subfields in one 32-bit value.

**Dependencies**
- This header depends on companion register-address headers or register enum tables not shown here; these macros only describe field placement, not register offsets.
- Consumers are low-level driver routines that pack/unpack MMIO values using these masks/shifts.
- The `// addressBlock:` comments are important integration hints: they show which hardware sub-block a macro family belongs to and imply which register base the caller must use.

**Integration role**
- Central ABI/tooling layer between hardware docs/register generators and the AMD display driver.
- Lets higher-level DC pipeline code program scaler, color conversion, LUT RAMs, cursor formatting, power gating, CRC/debug, and perf counters without hardcoding bit literals.
- Repetition across instances suggests the same programming model is reused per display pipe, with only the numeric instance suffix changed.

**Risks**
- This chunk starts mid-definition (`_G2_MEM_PWR_FORCE__SHIFT`), so it is a partial view; do not assume completeness for the surrounding register family.
- Manual edits are high-risk: one wrong mask/shift silently corrupts hardware programming.
- Instance confusion is easy: `DSCL2_*` and `DSCL3_*`, `CM2_*` and `CM3_*` are structurally similar but target different pipes.
- Many LUT region registers pack two region descriptors into one register; off-by-one or wrong-field writes would be hard to diagnose.
- Power-control and update-pending bits imply sequencing requirements that are not documented here; callers must rely on external logic/specs.

**Study notes**
- Learn the file as repeated templates per block: power control/status, control flags, LUT index/data/write-enable, region descriptors.
- `*_UPDATE_PENDING`, `*_CONFIG_STATUS`, and `*_MEM_PWR_STATE` fields are key synchronization/status hooks.
- LUT-heavy sections show hardware supports piecewise/exponential mappings via RAMA/RAMB region tables, then shaper and 3D LUT stages.
- The header is descriptive rather than behavioral: useful for understanding hardware surface area, but insufficient alone to infer programming order or valid value ranges beyond bit widths.
