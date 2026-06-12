# Chunk Research: chunk_5985611e1bcd_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 25169-27741

## Scope

This chunk is a generated-style AMD DCN 4.1.0 register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, storage definitions, executable statements, branches, or loops.

The range starts in the tail of the `ABM2` adaptive-backlight block, covers the complete visible `ABM3` block, four repeated output-pixel-processor instance groups (`DPG`, `FMT`, `OPPBUF`, `OPP_PIPE`, and `OPP_PIPE_CRC` for instances 0-3), four `DSCRM` DSC-remapper blocks, top-level OPP masks, four `ODM` input blocks, the full `OTG0` timing-generator block, and the beginning of the `OTG1` timing-generator block through the first part of `OTG1_OTG_TRIGA_CNTL`.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants define packed bit positions and masks for 32-bit display hardware registers. The companion register offsets are not in this file; consumers combine these field constants with register-address macros from the matching DCN 4.1.0 offset header and with AMDGPU register access helpers such as `REG_SET`, `REG_SET_FIELD`, `REG_GET`, or generated register tables.

Major macro families in this chunk:

- `ABM2` tail masks for luma statistics, min/max pixel thresholds, histogram/luma sample-rate controls, histogram-bin shift/index/result windows, and the backlight master lock.
- Complete `ABM3` masks for PWM backlight levels, ambient/user/target/current/final/min duty-cycle values, ABM PWM control, group-2 register locking, ACE piecewise-linear controls, histogram/luma statistics, HGLS read progress, sample rates, histogram-bin access, and master locking.
- `DPG0`-`DPG3` display-pattern-generator masks for mode control, dynamic/ramp settings, pattern dimensions, RGB/YCbCr color values, offset segment, and status.
- `FMT0`-`FMT3` output formatter masks for component clamps, dynamic expansion, format control, bit-depth/truncation/dithering configuration, random seeds, clamp control, side-by-side stereo, 4:2:0 memory control, and 4:2:2 control.
- `OPPBUF0`-`OPPBUF3` output-buffer masks for OPP buffer enables/memory power state, 3D parameters, addressable buffer dimensions, and related control bits.
- `OPP_PIPE0`-`OPP_PIPE3` masks for OPP pipe clock gating and soft-reset style pipe controls.
- `OPP_PIPE_CRC0`-`OPP_PIPE_CRC3` masks for CRC enable/reset/selection, CRC masks, and RGB result registers.
- `DSCRM0`-`DSCRM3` masks for DSC-forwarding and stream-combiner/remapper selection fields.
- Top-level `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` masks for OPP clock gating/status, ABM selection, and ABM pipe enablement.
- `ODM0`-`ODM3` masks for OPTC input soft reset, underflow interrupt/status/clear bits, data-source selection, input segment selection, format/bytes-per-pixel, width configuration, clock control, memory mode/depth, and spare registers.
- `OTG0` masks for timing totals, blanking, syncs, trigger controls, force-count/flow/stereo/interlace controls, live status/readback, snapshots, interrupts, update locks, vertical interrupt positions, CRC windows/results, static-screen status, 3D structure, global-swap-lock and global-control windows, dynamic refresh rate controls, M_CONST DTO, request control, pipe update status, p-state, and spare register.
- `OTG1` begins a repeated timing-generator instance and includes masks from horizontal/vertical timing through the first `TRIGA` control field group at the chunk boundary.

## Control Flow

There is no software control flow in the chunk. Runtime control flow exists in driver code that includes this header and applies the macros during register read-modify-write sequences.

The implied hardware programming flow is:

1. Select the target register address or indexed-register offset from the matching DCN 4.1.0 offset definitions.
2. Use the appropriate `__SHIFT` and `_MASK` pair from this file to encode, update, or extract a field.
3. Preserve unrelated bits when programming partial-width fields.
4. For status/interrupt/lock fields, follow sequencing and polling rules from driver code or hardware specification, because this generated mask header does not encode access type or timing requirements.

The repeated instance layout is part of the control model. `DPG/FMT/OPPBUF/OPP_PIPE/CRC` instances 0-3 describe four OPP pipelines; `ODM0`-`ODM3` describe four OPTC input paths; `OTG0` and `OTG1` are timing-generator instances where `OTG1` continues beyond this chunk.

## State And Side Effects

The macros themselves define no runtime state and have no side effects. When consumed by driver code, they describe hardware state in the DC display pipeline:

- Backlight and adaptive-brightness state: ABM PWM levels, ABM enable/bypass bits, ambient/user level inputs, current/target duty cycle, ACE PWL tables, histogram/luma counters, min/max thresholds, sample-rate counters, read-progress/missed-frame status, and group/master locks.
- Pattern and formatter state: test-pattern enablement, ramp dimensions, output colors, clamp ranges, truncation, spatial/temporal dithering, pixel encoding, stereo packing, 4:2:0/4:2:2 controls, and formatter seeds.
- OPP buffer and pipe state: buffer enablement, memory power/ready state, pipe clock gating, resets, CRC selection/masks/results, and DSC forwarding.
- ODM input state: source selection from DPP/ODM/MPC paths, input segment selection, format and bytes-per-pixel, width configuration, input clock enable/status/reset, memory config, underflow status/current/int/clear bits, and pending double-buffer updates.
- OTG timing state: horizontal/vertical total and blank/sync coordinates, dynamic vertical total controls, trigger selection/status/clear, force-count events, flow control, stereo/interlace status, live HV counters, snapshots, vertical interrupts, CRC windows/results, static-screen detection, 3D structure controls, GSL/global-update lock windows, vstartup/vupdate/vready positions, dynamic refresh rate events, pipe update pending bits, p-state keepout, and OTG clock/reset/busy state.

Most values are subfields inside 32-bit registers. Full-width masks such as `0xFFFFFFFFL` appear for payload/result registers, while high-bit flags such as lock, busy, pending, and clear bits commonly use `0x80000000L` or other upper bits. Callers must treat the mask constants as unsigned 32-bit hardware fields even though the literals use the historical `L` suffix.

## Dependencies

This header segment depends on the companion DCN 4.1.0 register offset header for actual register addresses. The shift/mask names visible here correspond to register-name families that must be paired with matching offset macros such as `ABM3_*`, `DPG*_*`, `FMT*_*`, `OPPBUF*_*`, `OPP_PIPE*_*`, `OPP_PIPE_CRC*_*`, `DSCRM*_*`, `ODM*_*`, and `OTG*_*`.

Runtime consumers depend on AMDGPU display register helper infrastructure and generated DCN register tables that map these macros into concrete hardware programming paths. Likely consumer areas include adaptive backlight management, output-pixel-processor setup, formatter/dithering setup, CRC capture, DSC remapping, ODM composition, timing-generator programming, interrupt handling, dynamic refresh rate, global swap lock, and vblank/update-lock handling.

Semantic details not present in this file include reset values, legal enumerations, read-only/write-only/write-one-to-clear behavior, power-domain requirements, polling timeouts, and sequencing restrictions. Those details must come from the hardware register database/specification or from the DCN 4.1.0 display driver paths that use these masks.

## Risks And Invariants

- Generated-header fragility: incorrect shifts or masks compile cleanly but can misprogram hardware fields.
- Shift/mask pairing is mandatory. A field's `__SHIFT` must be used with the same register and field's `_MASK`; many repeated instance names differ only by numeric suffix.
- Instance repetition is intentional. `DPG0`-`DPG3`, `FMT0`-`FMT3`, `OPPBUF0`-`OPPBUF3`, `OPP_PIPE_CRC0`-`OPP_PIPE_CRC3`, `DSCRM0`-`DSCRM3`, and `ODM0`-`ODM3` should remain mechanically aligned unless the register spec says otherwise.
- Status and clear fields sit near interrupt-enable/type/status fields in several registers. The masks do not indicate whether a clear field is write-one-to-clear or whether status bits are sticky.
- Lock and pending bits appear throughout ABM, ODM, and OTG global/update controls. Driver code must avoid updating double-buffered fields in the wrong phase or while a lock/pending condition is active.
- Timing fields are narrow, commonly 15-bit X/Y/total fields with masks such as `0x00007FFF` and `0x7FFF0000`. Larger mode timings or malformed values must be validated outside this macro layer.
- The chunk includes `OTG0_OTG_DRR_CONTOL2`, preserving the generated register spelling `CONTOL2`. Consumers must use the generated name exactly rather than "correcting" it locally.
- High-bit and full-width masks with `L` literals can interact poorly with signed arithmetic if callers do not use the register helper macros or unsigned types.

## Unresolved Cross-Chunk References

- The range starts after the beginning of the `ABM2` block. Earlier `ABM2` control, ACE, HGLS, luma, and histogram definitions are outside this chunk.
- The file-level include guard, generator provenance, and preceding DCN 4.1.0 register families are outside this range.
- The matching DCN 4.1.0 offset header is required to map these shift/mask macros to concrete register addresses.
- Driver source files are required to explain which fields are actively programmed, which status bits are polled or cleared, and which legal values are used for enumerated fields.
- `OTG1_OTG_TRIGA_CNTL` is incomplete at the chunk boundary: the range includes its shifts through `OTG_TRIGA_CLEAR__SHIFT` but the corresponding masks and later `OTG1` timing-generator registers are in the following chunk.
- Later chunks are needed for the rest of `OTG1` and any additional `OTG2`/`OTG3` instance blocks that mirror `OTG0`.
