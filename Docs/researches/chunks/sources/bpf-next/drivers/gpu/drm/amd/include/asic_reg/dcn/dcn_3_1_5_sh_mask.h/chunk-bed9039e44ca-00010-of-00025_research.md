## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

Partial view of a generated AMD DCN 3.1.5 register bitfield header. This chunk defines `#define` constants for register field shifts and masks used by AMDGPU display code when programming DCN display hardware registers. There is no executable logic here, only C preprocessor symbols mapping hardware register fields to bit positions.

Important symbol groups visible:

- `MPCC_OGAM2_*` and `MPCC_OGAM3_*`: output gamma/gamut remap fields for MPC/MPCC blocks, including OGAM LUT control, RAM A/B region layout, start/end/offset/slope/base fields, and gamut remap coefficient registers.
- `MPC_OUT{0..3}_*`: output mux, denorm clamp, CSC coefficient format, CSC mode, and CSC matrix coefficient fields for four MPC outputs.
- `MPC_RMU_*`: RMU mux/memory power controls, shaper LUT controls for RMU0/RMU1, RAM A/B shaper region descriptors, 3D LUT mode/index/data/read-write controls, normalization, offset, and scale fields.
- `ABM0_*` and `ABM1_*`: adaptive backlight management and PWM register fields, including ambient/user/target/current/final/min duty levels, ABM control, sample-rate controls, lock/update flags, ACE slope/offset/threshold fields, histogram/luma statistics, and read-progress flags.

The field convention is consistent: each hardware register field has a `__SHIFT` macro and a corresponding `_MASK` macro, usually with register and field names separated by double underscores. Masks use `L` suffixes and are intended for 32-bit register operations. Repeated RAM region macros pack two regions per register: lower region fields at shift `0x0`/`0xc`, upper region fields at `0x10`/`0x1c`, with LUT offset masks like `0x000001FFL` and segment masks like `0x00007000L`.

Dependencies are implicit: this header is meant to be included by AMD display driver source that already has register access helpers/macros capable of applying shift/mask pairs. It does not include types, functions, or other headers in this chunk. Integration role is ABI/binary-tooling relevant because these constants encode hardware register layouts; changing them changes MMIO programming behavior for DCN 3.1.5 ASICs.

Risks:

- The chunk begins mid-definition, so surrounding include guards, provenance comments, and earlier register fields are not visible.
- Any manual edit to a mask/shift risks corrupting display pipeline programming, especially LUT, CSC, RMU, ABM, and power-control paths.
- Many symbols are mechanically repetitive; copy-paste or generator errors can be hard to spot without comparing against hardware register specs.
- Lock/update/pending bits in ABM fields suggest sequencing-sensitive hardware programming; misuse by callers could cause missed frame updates or stale readback.

Study notes:

- Treat this file as generated hardware metadata, not handwritten driver logic.
- Learn the naming pattern first: block/register/field plus `SHIFT` or `MASK`.
- Pay attention to repeated instances: `OGAM2` vs `OGAM3`, `MPC_OUT0..3`, `RMU0..1`, `ABM0..1`.
- For actual behavior, inspect the C files that consume these macros; this chunk only defines bit positions and masks, not programming order or policy.
