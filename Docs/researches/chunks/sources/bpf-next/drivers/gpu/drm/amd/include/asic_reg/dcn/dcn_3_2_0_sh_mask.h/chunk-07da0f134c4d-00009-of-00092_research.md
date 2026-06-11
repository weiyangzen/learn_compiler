## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial chunk of a generated AMD DCN 3.2.0 register bitfield header. It defines `#define` constants for hardware register field shifts and masks, with no functions, structs, includes, or executable logic visible. The file is ABI/binary-tooling relevant because these constants encode exact MMIO register layouts for display hardware programming.

Important visible register groups:

- `MPCC_MCM2_*`: tail of MCM2 1D LUT RAM A/B region definitions and `MPCC_MCM_MEM_PWR_CTRL`.
- `MPCC_MCM3_*`: shaper LUT, shaper RAM A/B, 3D LUT, 1D LUT RAM A/B, output offsets/scales, and memory power-control fields.
- `MPC_OUT{0..3}_*`: output mux, denorm clamp/control, output CSC mode, coefficient format, and CSC coefficient pairs.
- `ABM0_*`, `ABM1_*`, `ABM2_*`: adaptive backlight/PWM, ACE, histogram/luma statistics, sample-rate, register-lock, and read-progress fields. `ABM2` is truncated at the end of the chunk.

Patterns to note:

- Every field generally has both `__SHIFT` and `_MASK` macros.
- Repeated indexed blocks use identical bit layouts with different instance prefixes, e.g. `MPC_OUT0_*` through `MPC_OUT3_*`, `ABM0_*` through `ABM2_*`, and `MPCC_MCM3_*`.
- LUT region pairs encode two regions per register: lower region at shifts `0x0`/`0xc`, upper region at `0x10`/`0x1c`, with masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, `0x70000000L`.
- Many lock/update/status fields occupy high bits, especially bit `0x1f` with mask `0x80000000L`.

Visible dependencies are purely preprocessor-level: consumers must combine these masks/shifts with register addresses defined elsewhere. No local validation exists here.

Risks:

- A wrong mask or shift silently programs the wrong hardware bits.
- The file is highly repetitive, so manual edits are error-prone.
- Names are long but semantically significant; shortening or deduplicating would likely break generated-driver conventions.
- The chunk starts and ends mid-file, so surrounding include guards, generation metadata, and adjacent register blocks are not visible.

Study notes: treat this as generated hardware schema data, not normal hand-written logic. When tracing behavior, search for these exact macro names in register write/read helpers to see how DCN color pipelines, MPC output CSC, ABM backlight, and LUT programming are wired.
