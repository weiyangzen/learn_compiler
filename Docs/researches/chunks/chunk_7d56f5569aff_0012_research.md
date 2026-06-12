# Chunk Research: chunk_7d56f5569aff_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 27343-29839

## Scope

This chunk is a contiguous slice of the generated AMD DCE 12.0 register shift/mask header. It contains preprocessor constants only: no functions, types, storage definitions, or executable control flow are introduced in this range.

The range starts in the middle of the `DCP5_GRPH_FLIP_CONTROL` register definition, after its `__SHIFT` constants and at the first visible `*_MASK` constant. It then covers the rest of the visible DCP5 display pipe 5 register fields, several following display pipe address blocks, the CRTC5 timing block, and the beginning of the FMT5 formatter block. The range ends in the middle of `FMT5_FMT_BIT_DEPTH_CONTROL`, after the temporal dither reset mask but before the `FMT_25FRC_SEL`, `FMT_50FRC_SEL`, and `FMT_75FRC_SEL` masks.

The visible address-block boundaries inside the chunk are:

- continuing `dce_dc_dcp5_dispdec` from the previous chunk through `DCP5_GRPH_SURFACE_COUNTER_OUTPUT`
- `dce_dc_lb5_dispdec`
- `dce_dc_dcfe5_dispdec`
- `dce_dc_dc_perfmon8_dispdec`
- `dce_dc_dmif_pg5_dispdec`
- `dce_dc_scl5_dispdec`
- `dce_dc_blnd5_dispdec`
- `dce_dc_crtc5_dispdec`
- beginning `dce_dc_fmt5_dispdec`

## APIs And Data Contract

The public surface is the set of `#define` names consumed by DCE 12.0 display code and register access helpers. This chunk contributes 2131 field constants: 1065 `__SHIFT` constants and 1066 `_MASK` constants. They are grouped under 343 visible register names.

Macro groups by block:

- `DCP5`: 654 defines across 136 register groups, covering graphics surface update/flip state, DFQ status, interrupts, compressed-surface address fields, prescale, input/output CSC matrices, common matrices, denorm/round/clamp/keying, degamma/gamut remap, spatial dithering, cursor control and update, LUT access, DCP CRC, DVMM PTE control, GSL, XDMA flip/recovery/underflow telemetry, regamma regions, alpha, and surface counters.
- `LB5`: 174 defines across 32 register groups, covering line-buffer data format, memory control/status, vline/vblank interrupt state, sync reset selection, keyer colors, buffer level/urgency/status, outstanding request status, MVP AFR flip controls, and MVP line insertion.
- `DCFE5`: 126 defines across 7 register groups, covering DCFE clock control, soft reset, memory power control/status, misc state, and flush control.
- `DC_PERFMON8`: 128 defines across 9 register groups, covering performance-counter selection, state, enable/reset control, counter-value interrupt configuration, and high/low counter values.
- `DMIF_PG5`: 92 defines across 11 register groups, covering pipe arbitration, watermark masking, urgency/stutter/low-power controls, repeater programming, pre-processing check control, and DVMM status.
- `SCL5`: 124 defines across 29 register groups, covering coefficient RAM access, scaler mode/tap/filter settings, viewport/overscan, update, sharpness/ALU controls, conflict status, and mode-change detection/masks.
- `BLND5`: 86 defines across 7 register groups, covering blender mode, alpha mode, stereosync, feedthrough, background color, global alpha, dig feeder enable, underflow interrupt, v-update lock, and register update status.
- `CRTC5`: 678 defines across 106 register groups, covering horizontal/vertical timing, vtotal/DRR control, sync generation, trigger controls, frame/count status, blank/interlace/stereo/snapshot/update locks, test patterns, master update, MVP in-band status, colors, vertical interrupts, CRC windows/data, external timing sync, static screen detection, 3D structure, GSL timing, range timing interrupts, and DRR control.
- `FMT5`: 69 defines across 6 register groups, covering clamp component limits, dynamic expansion, formatter control, and the first part of bit-depth/truncation/dithering control.

Every macro follows the generated naming contract:

```c
#define <REGISTER>__<FIELD>__SHIFT  <bit offset>
#define <REGISTER>__<FIELD>_MASK    <bit mask>
```

The macros are intended to be paired with register address constants from companion generated headers such as `dce_12_0_d.h` and with register read/modify/write helpers in the AMD display driver. Consumers use the shift and mask values to encode or extract bitfields without hard-coding offsets.

## Control Flow

There is no runtime control flow in this chunk. At compile time, inclusion of `dce_12_0_sh_mask.h` exposes these constants to C translation units.

The runtime control flow that depends on this data lives in AMDGPU display and graphics code that includes this header. Repository-wide visible include users include:

- `drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- `drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- `drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
- `drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
- `drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- `drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- `drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`

The typical consumer flow is: choose a DCE 12.0 register address, compose a new register value by clearing the field mask and OR-ing a shifted field value, then write it through MMIO; or read an MMIO register, mask and shift the field, and branch in driver code based on the decoded value.

## State And Semantics

The header itself holds no mutable state. Its constants describe hardware state layouts for the DCE 12.0 display engine, especially pipe instance 5. Mutability is in the hardware registers addressed by other generated headers and accessed by driver code.

Important state domains represented by this chunk include:

- Graphics plane state: surface address-in-use fields, flip controls, DFQ reset/status, update/interrupt status, compressed surface fields, XDMA flip and recovery telemetry, cursor state, and surface counters.
- Color pipeline state: prescale values, input/output CSC matrices, common matrices, denorm, output rounding/clamping, keying, degamma, gamut remap, LUT access, regamma piecewise regions, alpha, formatter clamps, and bit-depth/dither controls.
- Scanout and timing state: line-buffer configuration, scaler coefficients/viewport/filtering, blender control and underflow state, CRTC timing totals, sync controls, blank/interlace/stereo controls, update locks, vertical interrupts, CRC windows, external timing sync, static screen, 3D structure, GSL, range timing, and DRR.
- Power/performance/status state: DCFE clock/reset/memory power/flush controls, DMIF arbitration/watermark/urgency/stutter controls, DVMM status fields, and perfmon counter selection/value/interrupt fields.

The numeric values are semantic hardware contracts. For example, a `*_MASK` value defines which bits of a 32-bit MMIO register belong to a field, while the matching `__SHIFT` value defines the least-significant bit position for encoding and decoding that field.

## Dependencies

This chunk depends on generated DCE 12.0 register address and offset headers for complete use. The shift/mask macros alone do not identify MMIO addresses; they must be paired with companion register definitions and instance-offset tables from the same ASIC register family.

The visible macros also depend on AMD display driver helper conventions. Code using these constants commonly relies on helper macros or functions that take a register address, a field mask, and a shift value to perform read/modify/write operations.

Hardware dependencies include the DCE 12.0 display block layout and the meaning of each pipe-5 register field. The source file appears generated from an ASIC register database; the generator and hardware database are not visible in this chunk.

Cross-file similarities are visible with other generated ASIC headers, such as DCN `*_sh_mask.h` files that define matching formatter bit-depth fields. Those similarities help show the naming pattern but do not prove that every DCE 12.0 field has identical semantics across ASIC families.

## Risks And Invariants

- The chunk starts and ends inside register definitions. `DCP5_GRPH_FLIP_CONTROL` needs the preceding lines for its `__SHIFT` constants, and `FMT5_FMT_BIT_DEPTH_CONTROL` needs the following lines for its final three FRC-selection masks.
- The file is generated data. Manual edits to bit positions or masks are high risk because there is no local executable logic to catch a wrong bitfield at compile time.
- Shift/mask pairs must stay synchronized. A correct mask with an incorrect shift, or the reverse, can silently encode the wrong field value into hardware.
- Register-name prefixes encode block and pipe instance. Accidentally using a `DCP5`, `LB5`, `SCL5`, `BLND5`, `CRTC5`, or `FMT5` field with another instance's address can write the wrong pipe or decode unrelated bits.
- Several fields are status, clear, pending, interrupt, reset, lock, or power-control bits. Even though this header is inert, consumers may trigger hardware side effects when writing masks for fields such as interrupt clear, soft reset, flush, update lock, underflow clear, CRC reset, static-screen clear, or timing-sync clear.
- Many color and timing fields are multi-bit fixed-point or packed values. The masks define storage width but not value range policy, scaling, signedness, or legal enumerations; those rules must come from hardware docs or higher-level driver code.
- The address-block comments are structural metadata, not C symbols. Tools that parse only `#define` lines may lose the block grouping needed to understand pipe ownership.

## Unresolved Cross-Chunk References

- The beginning of `DCP5_GRPH_FLIP_CONTROL` is before line 27343, including the visible fields' `__SHIFT` constants at lines 27339-27342.
- The earlier part of the DCP5 address block, including the block marker and preceding graphics plane register groups, is outside this chunk.
- The final masks for `FMT5_FMT_BIT_DEPTH_CONTROL` continue after line 29839 at lines 29840-29842, followed by additional FMT5 dither seed, clamp, CRC, and formatter registers.
- Companion generated headers that provide register addresses, base indices, and instance offsets are outside this chunk.
- The driver code that gives these fields operational behavior is outside this chunk; this report can identify likely consumers from includes but not the full write/read paths for every field.
- The ASIC register database or generator that produced the constants is not present here, so the hardware-level derivation of each mask and shift remains external.
