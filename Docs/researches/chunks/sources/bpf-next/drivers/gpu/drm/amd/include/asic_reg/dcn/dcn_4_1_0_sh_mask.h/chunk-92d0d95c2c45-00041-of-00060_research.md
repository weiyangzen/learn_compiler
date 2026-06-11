## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for shift positions and masks used to access fields in display PHY/link-related registers, mostly under `DPCSSYS_CR1_*`. The visible content is data-only C preprocessor metadata: no functions, types, includes, or executable logic appear in this chunk.

Important symbol families include per-lane RAW AON lane register fields for `LANE1`, `LANE2`, `LANE3`, and generic `LANEX`. These repeat the same field layouts for RX adaptation, DFE, slicer, signal detect, DCC calibration, MPLL enable/disable, firmware config, lane transceiver mode, and TX/RX override controls. Most registers are 16-bit-wide masks using `L`-suffixed hex literals such as `0xFFFFL`, `0x00FFL`, and single-bit masks.

Key configuration patterns:
- `__SHIFT` macros give bit offsets.
- `_MASK` macros give the already-shifted field mask.
- Many fields reserve upper bits explicitly, for example `RESERVED_15_8_MASK 0xFF00L`.
- Common full-register fields use `VAL_MASK` or `DATA_MASK` as `0xFFFFL`.
- Calibration/status bits include `INIT_PWRUP_DONE`, `RX_ADAPT_DONE`, `LANE_CMNCAL_MPLL_STATUS`, and `LANE_CMNCAL_RCAL_STATUS`.
- Fast-path control bitmaps are exposed through `DIG_FAST_FLAGS` and `DIG_FAST_FLAGS_2`.

The latter part transitions from lane-local definitions to supervisor-level `DPCSSYS_CR1_SUPX_DIG_*` registers. These cover ID code halves, reference clock override, MPLLA/MPLLB divider and HDMI clock overrides, PLL override inputs, SSC peak/step-size fields, fractional-N PLL quotient/remainder/denominator fields, charge-pump controls, supervisor override input/output, prescaler override, and voltage level override.

Dependencies are implicit: consumers are AMD DRM/DC display code that includes this header alongside matching address headers and register access helpers. The macros are meant to be combined with read-modify-write helpers or field packing/unpacking code elsewhere. This chunk alone does not show those helpers or the base register addresses, so exact call sites and access semantics are not visible.

Integration role: this header is ABI/binary-tooling-relevant in the sense that it encodes hardware register layout. Correct masks and shifts are required for programming DisplayPort/HDMI PHY behavior, PLL setup, RX adaptation, signal detection, and calibration. The duplicated lane-specific macro names allow code to target concrete lanes or use generated tables.

Risks:
- A wrong shift or mask can silently corrupt adjacent reserved/control bits in hardware registers.
- The lane families are highly repetitive, so copy-generation errors could affect one lane while others remain correct.
- Reserved masks are documented as macros but do not themselves prevent writes; callers must avoid setting reserved bits.
- Values wider than the mask must be sanitized by users of these macros.
- Since this is a partial chunk, file guards, includes, provenance comments, and surrounding register families are not visible.

Study notes: read these macros as register field definitions, not business logic. For each register, pair `FIELD__SHIFT` with `FIELD_MASK`; the mask is already positioned in the register. The visible structure suggests a generated ASIC register database where comments name each register, followed by its fields. Compare lane `1/2/3/X` blocks when investigating hardware-lane behavior, and compare `MPLLA` versus `MPLLB` supervisor blocks when studying clock/PLL configuration.
