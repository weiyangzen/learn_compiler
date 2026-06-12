# Chunk Research: chunk_acc76208528b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`
Line range: 1-8495

## Scope

This chunk is the opening slice of the generated AMD SOC24 enum header. It contains the AMD MIT-style license, opens the `_soc24_ENUM_HEADER` include guard, defines compatibility aliases from `GL__*` names to `BLEND_*` names when `_DRIVER_BUILD` and `GL_ZERO` are not defined, and then declares generated `typedef enum` constants for SOC24/GC/display register field values.

The range is data-only C declarations. It has no functions, structs, inline helpers, executable statements, or direct MMIO access. It contains 767 visible `typedef enum` starts and 766 enum closures; the count difference is because the requested range ends inside `DP_STREAM_ENC_READ_CLOCK_CONTROL` at line 8495, one line before that enum's closing brace.

Major enum families visible in this chunk include generic GC/cache/perfmon values, SDMA event selectors, display color/scaler/cursor values, DC perf counters, HUBP/HUBBUB/MPC/MPCC/FMT/OPP/OTG timing and CRC values, DMCUB/DMU/DCCG clock and interrupt values, DP/DIG/HDMI/TMDS/DOUT_I2C/DIO/DME/VPG/AFMT values, DP AUX values, HPD values, HPO top values, and the start of DP stream encoder values.

## APIs And Data Defined

- The public API surface is a large set of C enum typedefs whose enumerators encode hardware register field values. Consumers include the header and pass these constants into bitfield setters, packet/register programming paths, or compile-time tables.
- The first compatibility block maps OpenGL-style blend names such as `GL__ZERO`, `GL__ONE`, `GL__SRC_ALPHA`, and `GL__ONE_MINUS_CONSTANT_ALPHA` to `BLEND_*` enumerators. Those aliases only exist outside `_DRIVER_BUILD` and only when `GL_ZERO` is absent.
- Early GC and memory enums cover command processor perfmon modes, SIMD count, GATCL1 request types, GL0/GL1/GL2 cache policies, GL2 NACKs, the large `GL2_OP` operation encoding table, GL2 operation masks, endian selection, MTYPE memory types, perfmon counter/SPM modes, compression modes, read/write policies, scope values, SDMA perf selectors, TCC MTYPE, and UTCL0/UTCL1 fault/request types.
- Display front-end color and pixel-processing enums define color/luma keying, denorm/truncation, crossbar channel selection, pre-CSC/pre-degamma modes, `SURFACE_PIXEL_FORMAT`, cursor modes, scaler coefficients, LUT configuration, color matrix/gamma choices, CRC source selection, and test-clock selectors.
- DC display pipeline enums cover performance counter state and interrupt control, HUBP surface tiling/chunk sizes, VM/page-table and flip/update modes, DMDATA state, response status, HUBBUB memory-power modes, MPC/MPCC blending/gamut/LUT controls, DPG/FMT/OPP/OPTC/OTG timing, CRC, trigger, stereo, update-lock, and vertical interrupt fields.
- System/display infrastructure enums cover DMCUB interrupt/timer fields, RBBMIF invalid-access type, IHC interrupt routing, DMU/SMU interrupt and clock state, DCCG audio DTO and clock-source selections, DIO/DIG stream mapping, DME/VPG metadata routing, AFMT/audio packet controls, DCOH and PHY mux controls.
- Link/output protocol enums cover DPHY, DP link/video/secondary packet/FEC settings, DIG front/back-end controls, HDMI packet/audio/deep-color/scrambler controls, TMDS pattern/transmitter controls, DOUT I2C transaction/arbitration fields, DIO miscellaneous reset/clock/mux fields, DP AUX arbitration/control/timing/error/ack fields, HPD interrupt polarity/ack fields, HPO top clock/test-clock fields, and DP stream mapper/stream encoder fields.
- `DP_STREAM_ENC_READ_CLOCK_CONTROL` starts at line 8493. Both visible enumerators are inside the range, `DP_STREAM_ENC_DCCG = 0` and `DP_STREAM_ENC_DISPLAY_PIPE = 1`, but the closing `} DP_STREAM_ENC_READ_CLOCK_CONTROL;` is on line 8496 outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The declarations influence driver control flow indirectly through the values selected by consuming code.

Typical consuming flow:

1. A SOC24 driver source includes `soc24_enum.h` together with SOC24 offset and mask headers.
2. Runtime code computes or reads a register value using generated masks/shifts from the companion headers.
3. The code writes one of these enum constants into the field, compares a field against an enum constant, or stores the constant in a table used by later register programming.
4. Hardware interprets the numeric value as a cache policy, memory type, perf counter mode, display timing selector, output protocol selector, interrupt ack/mask value, reset state, or link-training/control setting.

Because enum values are hardware ABI data, a wrong value can redirect later branches in driver code or make a register write request a different hardware behavior without changing C control flow in this file.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants affect hardware state when used by consumers: VM PTE memory type, cache allocation policy, GL2 operation encoding, SDMA/perfmon event selection, DCHUB/HUBP surface and flip state, scaler/color/cursor configuration, display timing generator state, audio/infoframe packet behavior, DP/HDMI/TMDS link state, AUX/I2C transactions, HPD interrupt handling, and power/reset/clock gating controls.
- Several enums represent state-machine values, including perfmon start/stop/reset modes, SPM state, flip/update locks, DMDATA completion/underflow/update state, OTG trigger/interrupt/force-count controls, DP AUX error/ack/reset states, and stream encoder active/overflow status.
- Many enums are binary enable/disable or ack/not-ack fields. These are stateful in the hardware even though they are simple integer constants in C.
- Numeric gaps and reserved enumerators are part of the hardware contract. Consumers must preserve the exact values rather than deriving dense C enum ordinals.

## Dependencies

- Direct local include users found in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.c`, and `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12.c`.
- SOC24 register offset and mask headers provide the companion register names, field masks, and shifts. This enum header supplies field values only.
- Generic AMDGPU helpers such as `REG_SET_FIELD`, `RREG32*`, `WREG32*`, SOC15 register access macros, VM PTE construction macros, and generated register tables are the likely use sites for these constants.
- `gmc_v12_0.c` uses SOC24 `MTYPE_*` values to encode GFX12 VM PTE memory type bits. `gfx_v12_0.c` uses `NUM_SIMD_PER_CU` for CU information. MMHUB/GFXHUB v12 code uses MTYPE values while programming memory hub registers.
- The `GL__*` alias block depends on `BLEND_*` enumerators being defined elsewhere when that compatibility path is enabled.
- Similar enum names exist in older ASIC enum headers such as `navi10_enum.h`; same names may be reused across generations but this file is the SOC24-specific value contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. These values are register-field encodings, not descriptive application enums.
- The include guard opens here and closes much later in the full file, so this chunk is not a standalone syntactically complete header.
- The requested range ends inside `DP_STREAM_ENC_READ_CLOCK_CONTROL`. Chunk-local parsers will see one unclosed enum unless they include line 8496 or intentionally allow cross-chunk continuation.
- Some enum names are broad and globally visible, for example `ENABLE`, `SCOPE`, `MTYPE`, `ReadPolicy`, `WritePolicy`, and `SURFACE_PIXEL_FORMAT`. Include order or duplicate definitions from other generated headers can cause collisions if translation units mix ASIC generations incorrectly.
- The `GL__*` macros are conditional and map to `BLEND_*` names not defined in this chunk. They can cause compile failures if used in a context where those targets are unavailable.
- Reserved values, spelling anomalies, and sparse ranges should not be normalized by hand. Examples visible in this chunk include reserved enumerators, non-dense operation encodings, and generated names such as `DP_AUX_GTC_SYNC_CONTROL_OFFSET_CALC_MAX_ATTEMPT__4_ATTAMPS`.
- Many enable/disable enums use hardware-specific polarity. Names such as `*_DIS`, `*_EN`, `*_ACK`, `*_CLEAR`, and `*_MASK` should be checked against the field mask documentation before assuming conventional boolean meaning.
- Manual edits are high risk because consumers may compile cleanly while programming wrong field values at runtime.

## Unresolved Cross-Chunk References

- Line 8496 contains the missing close of `DP_STREAM_ENC_READ_CLOCK_CONTROL`; following chunks contain later DP stream encoder and DP SYM32 encoder enums.
- The rest of `soc24_enum.h` after line 8495 contains additional SOC24 enum families and the closing `#endif`.
- Field masks, shifts, and register offsets are outside this chunk, so bit positions and absolute MMIO addresses cannot be verified here.
- Runtime behavior is outside this header in GFX, GMC, GFXHUB, MMHUB, KFD, SDMA, and display/link code that consumes these constants.
- The generator source or hardware register database explaining sparse values, reserved values, aliases, and block ordering is not visible in this chunk.
