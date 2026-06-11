## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.2 register bitfield header. It defines `#define` constants for register field shifts and masks, used by display driver code to pack, unpack, set, and read MMIO register fields safely.

Important visible symbol groups:

- `MPCC_OGAM3_*`: output gamma / gamut remap definitions for MPCC OGAM instance 3.
  - Defines RAM A/B region LUT offsets and segment counts for regions `0_1` through `32_33`.
  - Defines per-channel start/end/base/slope/offset fields for RAMB.
  - Defines gamut remap coefficient format, mode/current mode, and matrix coefficient pairs such as `C11_C12_A`, `C33_C34_B`.
- `MPC_OUT[0-3]_*`: output mux, denorm, clamp, and output CSC fields.
  - Repeated four-output pattern for mux selection, rate/flow control, denorm clamp min/max, and CSC matrix programming.
  - `MPC_OUT_CSC_COEF_FORMAT` exposes per-output coefficient format bits.
- `MPC_RMU_*`: remap unit control, memory power, shaper LUT, 3D LUT, RAMA/RAMB region programming.
  - Two RMU instances are visible: `MPC_RMU0_*` and `MPC_RMU1_*`.
  - Includes shaper LUT index/data/write-enable, shaper offsets/scales, 3DLUT mode/index/data/read-write controls, and output normalization/offset/scale fields.
- `ABM[0-2]_*`: adaptive backlight management / PWM / histogram-luma-statistics fields.
  - Repeated ABM blocks define ambient/user/target/current/final/minimum PWM levels.
  - Control fields include ABM enable, bypass, auto-update, sample rates, register locks, ACE slope/offset/thresholds, histogram controls/results, luma stats, and backlight master lock.

Dependencies are implicit preprocessor consumers: this file provides only constants, not functions or types. It likely pairs with adjacent address headers that define register offsets and with AMD DC helper macros that combine `*_SHIFT` and `*_MASK` into register writes. The `L` suffix on masks indicates long integer constants for C preprocessor use.

Integration role: this is ABI/hardware-description glue between AMD display driver logic and DCN 3.1.2 hardware registers. Correctness depends on exact bit positions matching silicon/register specs. Driver code can use these symbols to avoid hard-coded numeric bit manipulation when programming color pipelines, gamma LUTs, output CSC, RMU shaper/3DLUT, and ABM/backlight behavior.

Risks:

- This chunk begins mid-definition: the first visible line appears to be missing `#define`, so the complete file context matters before treating the snippet as syntactically representative.
- Repeated macro families are easy to copy with off-by-one region/index errors; region pairs consistently use low field at shift `0x0`/`0xc` and high field at `0x10`/`0x1c`.
- Register lock/update-pending fields such as `*_LOCK`, `*_REG_UPDATE_PENDING`, and frame-start update fields imply sequencing requirements in callers; writing fields without respecting locks could cause missed-frame or stale-register behavior.
- Full-width masks like `0xFFFFFFFFL`, high-bit locks like `0x80000000L`, and signedness of `long` should be handled carefully in expressions to avoid sign-extension or type warnings.

Study notes:

- Treat each comment line as the register name and each following pair as field-level shift/mask metadata.
- The repeated `R/G/B`, `A/B RAM`, `OUT0-OUT3`, `RMU0/RMU1`, and `ABM0-ABM2` patterns are the main structure.
- For learning, trace one field family end to end: e.g. `MPC_RMU0_3DLUT_*` shows mode selection, index, data payload, 30-bit data path, read/write control, and output scaling fields.
