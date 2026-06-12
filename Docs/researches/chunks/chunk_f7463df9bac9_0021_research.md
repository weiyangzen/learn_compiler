# Chunk Research: chunk_f7463df9bac9_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 44317-46535

## Scope

This chunk is a generated-style hardware register field header section for AMD DCN 3.5.1 display blocks. It contains 2,219 `#define` entries, almost entirely paired `__SHIFT` and `_MASK` constants. There are no C functions, structs, conditionals, or direct executable control flow in this line range. The API surface is the preprocessor namespace consumed by AMD display register helper macros such as `FN`, `FD`, `REG_SET`, `REG_UPDATE`, and `REG_GET` in display driver code.

The chunk begins inside the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33` definition group and ends inside the `AZCONTROLLER1_CORB_SIZE` group, so both edges depend on adjacent chunks for complete register-field coverage.

## APIs and Macro Surface

- `MPCC_OGAM3` output gamma/gamut definitions at lines 44317-44376 cover the tail of RAMB region 32/33 and gamut remap coefficient format, mode, and A/B matrix coefficient fields. Matrix coefficient registers use two 16-bit fields per register, typically low half at shift `0x0` and high half at shift `0x10`.
- `MPC` definitions at lines 44377-44868 cover clock control, soft reset, CRC control/result selection, performance event enable, bypass background color, host read control, DPP/OPP/MPCC pending status, vupdate lock address/config/current fields, DWB muxing, output muxes, denorm controls, and output CSC coefficient fields for outputs 0-3.
- `DC_PERFMON22` and `DC_PERFMON23` at lines 44869-44994 and 45371-45496 define performance counter control, counter state, monitor control, high/low result, and current-value/interrupt-misc fields. These two blocks have mirrored field layouts.
- `AFMT5` at lines 44995-45136 defines audio formatter fields: 60958 channel status words, audio packet controls, infoframe controls, VBI packet control, memory power, ramp controls, status, CRC controls, and CRC results.
- `VPG9` at lines 45137-45304 defines video packet generator fields for generic packet access/data, ISRC data, MPEG info packets, generic status, memory power, and large GSP frame/immediate update control bitmaps.
- `DME9`, `HPO_TOP`, and `DP_STREAM_MAPPER_CONTROL0-3` at lines 45305-45370 define DME control/memory fields, HPO top clock/hardware controls, and stream-mapper enables.
- `ABM0` through `ABM3` at lines 45497-46504 define four repeated adaptive backlight management instances. Each instance includes PWM level/duty/control fields, update sample rate, register locks, ABM control, IPS/CSC coefficient selection, ACE slope/threshold/control fields, HGLS readback state, luma statistics, sample-rate controls, histogram bin shift/index data, histogram result registers 1-24, and backlight master lock.
- `DPIA_MU_RBBMIF` at lines 46505-46520 defines timeout delay/hold, timeout disable, invalid access flag/type/address, timeout readback, and status-clear fields.
- `AZCONTROLLER1` at lines 46521-46535 begins CORB audio controller command ring fields: write pointer, read pointer/reset, control bits, memory error status, and the first three `CORB_SIZE` constants.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. Data flow is indirect and compile-time:

1. Driver modules name a register and field through helper macros.
2. The helper macros concatenate register and field tokens into this header's `REG__FIELD__SHIFT` and `REG__FIELD_MASK` symbols.
3. Register access code uses the shift/mask pair to encode writes or decode reads against memory-mapped hardware registers.

Most groups follow a strict pairing pattern: every field has one `__SHIFT` and one `_MASK`. Multi-field registers split a 32-bit value into named bit ranges. Repeated hardware instances use numbered prefixes (`MPC_OUT0-3`, `DC_PERFMON22/23`, `ABM0-3`, `DP_STREAM_MAPPER_CONTROL0-3`) with identical or near-identical layouts.

## State Represented

The state exposed by this chunk is hardware state, not local software state:

- MPC state includes reset bits, clock-gating/test clock selection, CRC configuration/results, update-pending status, mux routing, output color-space conversion, denormalization, and vupdate locking.
- Perfmon state includes event selection, counter control, run/active/interrupt bits, counter state selectors, monitor current values, and overflow/status fields.
- AFMT/VPG state controls HDMI/DP audio and metadata packet formatting, packet memory power, packet data windows, and update timing.
- HPO/DME/DP stream mapper state controls high-performance output clocks, DME memory/control behavior, and stream enable mapping.
- ABM state covers backlight PWM levels, update cadence, ACE parameters, HGLS/statistics readback, histogram results, and multiple lock/update-pending bits.
- DPIA RBBMIF state exposes timeout and invalid-access diagnostics.
- AZCONTROLLER1 CORB state exposes command-ring pointer, reset, DMA enable, interrupt enable, and size/capability bits.

## Dependencies

This header depends on the matching DCN 3.5.1 register address header and on generated register list structures elsewhere in the AMD display stack. The macros are meaningful only when paired with register address symbols and register access helpers that know how to map a block instance to MMIO addresses.

Consumers are expected to include this through ASIC-specific display register headers, then access fields via token-concatenating helper macros. A missing or incorrect shift/mask here can silently corrupt hardware programming even when C code compiles cleanly.

## Risks

- Boundary incompleteness: line 44317 starts after the `REGION32` shift definitions for `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33`, and line 46535 stops before `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK`.
- Generated macro drift: these constants must match the hardware register spec and the companion address header. Manual edits are high risk because the compiler cannot validate semantic correctness of bit positions.
- Pairing assumptions: register helpers generally assume each used field has both a shift and mask macro. Any missing half, naming mismatch, or suffix typo breaks token concatenation or, worse, causes use of a different field.
- Repeated-instance consistency: `ABM0-3`, `MPC_OUT0-3`, `DC_PERFMON22/23`, and stream-mapper groups are repetitive. Copy-generation errors would be hard to spot visually and could affect only one pipe or instance.
- Lock/update fields: many ABM and MPC fields include register locks, pending bits, and update-at-frame-start controls. Incorrect masks around bit `0x1f`/`0x80000000L` or pending bits could lead to stale programming, missed frame updates, or synchronization issues.
- Full-width masks: many result/data fields use `0xFFFFFFFFL`. Callers must treat these as full 32-bit hardware values and avoid signed-width surprises in local arithmetic.

## Unresolved Cross-Chunk References

- `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33` is incomplete at the start of this chunk. Lines 44315-44316 define the missing `REGION32` shift fields in the previous chunk.
- Earlier `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_*` groups are outside this chunk and are needed to understand the full OGAM RAMB region table.
- `AZCONTROLLER1_CORB_SIZE` is incomplete at the end of this chunk. Line 46536 defines `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK` in the next chunk.
- Later `AZCONTROLLER1` RIRB, immediate command/response, DMA position, stream descriptor, and audio controller fields continue beyond this chunk.
- Address definitions for all registers named here are outside this `_sh_mask` file section and must be resolved from companion ASIC register headers.
