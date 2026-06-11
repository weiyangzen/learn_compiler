## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

This chunk is a generated register bitfield header for DCN 2.1 display hardware. It contains only `#define` macros naming per-register field `__SHIFT` and `__MASK` values, grouped by `addressBlock` comments. Its purpose is to let driver code encode and decode MMIO register fields without hardcoding bit positions.

Important visible symbol groups:
- `DSCL1_*` and `DSCL2_*`: display scaler control fields for coefficient RAM programming, tap counts, scale ratios, init fractions/integers, overscan, recout/MPC sizing, line-buffer partitioning, and scaler/obuf memory power control.
- `CM1_*` and `CM2_*`: color-management pipeline fields for ICSC matrices, gamut remap matrices, bias/coefficient format, degamma and blend-gamma LUT programming, shaper LUTs, HDR/3D LUT controls, memory power state, and debug access.
- `DC_PERFMON12_*`: performance monitor/counter selection, state, interrupt, and readback fields.
- `DPP_TOP2_*`: top-level DPP clock gating, soft reset, CRC capture, and host read throttling.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: pixel-format conversion, float bias/scale, color keying, alpha LUT, and cursor programming.

Dependencies and integration role:
- The file is compile-time data only; there are no functions or types here.
- Naming shows tight coupling to register-address definitions and MMIO helper code elsewhere, because masks alone are only useful when paired with register offsets and register read/write packing logic.
- Instance suffixes (`1`, `2`, `12`) indicate replicated hardware blocks; the same logical register families are re-emitted per pipeline/perfmon instance rather than abstracted.

Risks:
- This is duplication-heavy and instance-specific, so copy/paste mistakes in consumers are easy if code mixes `DSCL1_*` with `DSCL2_*` or `CM1_*` with `CM2_*`.
- Many fields split values across packed subfields, especially LUT region descriptors and `*_INIT_{FRAC,INT}` pairs; incorrect shift/mask composition would silently misprogram hardware.
- Power-control/status fields (`*_MEM_PWR_*`) and update-pending bits suggest sequencing sensitivity; writes likely need synchronization, but that logic is not visible in this chunk.
- The chunk is partial: `CM2` definitions are cut off mid-block, so any review of completeness or symmetry must be deferred.

Study notes:
- Read the file as a hardware schema, not business logic.
- The `addressBlock:` comments are the main structural guide; they map the display pipeline into scaler, color, perfmon, top-level DPP, converter, and cursor subblocks.
- The repeated `__SHIFT`/`__MASK` pattern is regular enough that consumers likely use common bitfield macros; tracing one register family such as `DSCL2_SCL_*` or `CM1_CM_3DLUT_*` is the fastest way to understand how the driver programs a block.
- For ABI/binary-tooling relevance, these constants effectively define the software view of the hardware register layout for this ASIC generation.
