# Chunk Research: chunk_c14e52dbf91b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`
Line range: 2696-5219

## Scope

This chunk is a generated-style C preprocessor register-offset surface for AMD DCN 3.0.1 display hardware. It contains only `#define` constants and address-block comments; there are no functions, structs, enums, includes, branches, or runtime statements in this line range. The API exposed by the chunk is the macro namespace consumed by DRM/AMD display code that programs memory-mapped display registers.

Every register macro has a paired `_BASE_IDX` macro. In this chunk all visible `_BASE_IDX` values are `2`, indicating consumers must combine the symbolic register offset with register-access helpers that understand base index `2` for these DCN blocks.

## Exported Macro Areas

The beginning of the chunk continues the HUBP2 block from the previous chunk with `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG` through measurement-window controls at lines 2696-2713. The chunk then defines the full visible HUBPREQ2, HUBPRET2, CURSOR0_2, and DC_PERFMON8 groups:

- `mmHUBPREQ2_*` at lines 2716-2879 maps surface pitch, VMID, primary/secondary surface and meta addresses, flip controls, surface-in-use tracking, TTU/QoS, VM aperture/TLB, blanking, prefetch, vblank, flip, nominal timing, per-line delivery, cursor settings, pixel-frequency conversion, and memory power registers for HUBP instance 2.
- `mmHUBPRET2_*` at lines 2882-2903 maps HUBP return/read-line control, interrupt, value, and status registers.
- `mmCURSOR0_2_*` at lines 2906-2941 maps cursor control, address, size, position, hotspot, stereo, destination offset, memory power, and DMDATA registers.
- `mmDC_PERFMON8_*` at lines 2944-2964 maps performance-counter control/state/value registers attached to the HUBP2 perfmon block.

The next visible HUBP instance is instance 3:

- `mmHUBP3_*` at lines 2966-3007 maps surface config/address/tiling, primary and secondary viewport geometry, request sizing, HUBP control/clock/VMPG/debug, and measurement-window controls.
- `mmHUBPREQ3_*` at lines 3010-3173 mirrors the HUBPREQ2 surface, VM, flip, prefetch, timing, TTU, DMDATA VM, and memory-power macro set for instance 3.
- `mmHUBPRET3_*`, `mmCURSOR0_3_*`, and `mmDC_PERFMON9_*` at lines 3176-3257 mirror the HUBPRET, cursor, and perfmon macro families for instance 3.

The remainder of the chunk starts DPP register instances. DPP0 is complete in this chunk:

- `mmDPP_TOP0_*` at lines 3260-3274 covers top-level DPP control, soft reset, CRC values/control, and host-read control.
- `mmCNVC_CFG0_*` at lines 3276-3340 covers pixel format, format control, floating-point conversion bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix banks, coefficient format, pre-degamma, and pre-realpha.
- `mmCNVC_CUR0_*` at lines 3342-3352 covers cursor color/control conversion registers.
- `mmDSCL0_*` at lines 3354-3424 covers scaler coefficient RAM access, filter setup, DSCL control/autocal/update, overscan, OTG blanking, recout/MPC sizing, line-buffer format/memory/status, DSCL memory power, and output-buffer control.
- `mmCM0_*` at lines 3426-3928 is a large color-management register map covering post-CSC, gamut remap, gamma correction LUTs and RAM A/B regions, blend gamma LUTs and RAM A/B regions, HDR multiplier, memory power/status, dealpha, coefficient format, shaper LUTs and RAM A/B regions, 3D LUT mode/index/data/read-write/output normalization/offsets, and test debug registers.
- `mmDC_PERFMON10_*` at lines 3930-3949 maps DPP0 perfmon counters.

DPP1 is also complete in this chunk:

- `mmDPP_TOP1_*`, `mmCNVC_CFG1_*`, `mmCNVC_CUR1_*`, and `mmDSCL1_*` at lines 3952-4116 repeat the DPP top, converter config, converter cursor, and scaler pattern for DPP instance 1.
- `mmCM1_*` at lines 4118-4619 repeats the large color-management map for DPP instance 1, including post-CSC, gamut, gamma, blend gamma, shaper, 3D LUT, memory-power, and debug registers.
- `mmDC_PERFMON11_*` at lines 4622-4641 maps DPP1 perfmon counters.

DPP2 begins in this chunk but is not complete here:

- `mmDPP_TOP2_*`, `mmCNVC_CFG2_*`, `mmCNVC_CUR2_*`, and `mmDSCL2_*` at lines 4644-4808 repeat the top, converter, cursor, and scaler macro sets for DPP instance 2.
- `mmCM2_*` begins at lines 4810-5219 and reaches only through `mmCM2_CM_SHAPER_RAMA_REGION_12_13_BASE_IDX`. The rest of the CM2 shaper RAMA/RAMB, memory-power, 3D LUT, debug, and likely DPP2 perfmon continuation is outside this chunk.

## Control Flow

There is no executable control flow. Compile-time control is limited to unconditional macro definitions. Runtime sequencing is imposed by external display driver code that includes this header and writes or reads these registers through AMD register-access macros.

The implied hardware programming flow visible from naming is:

1. Configure HUBP surface addressing, viewport, VM, prefetch, flip, timing, and request behavior.
2. Configure cursor and DMDATA registers for each HUBP instance.
3. Configure DPP top, converter, scaler, and color-management blocks per DPP instance.
4. Optionally access perfmon blocks to count or inspect display-pipeline behavior.

That sequence is inferred from register names only; this chunk does not implement or enforce it.

## State Model

The state represented here is hardware state, not C storage. Each macro names a memory-mapped register offset. Consumers likely use these constants with generated field-mask/shift headers and register read/write helpers.

Important state categories visible in the chunk include:

- Surface and metadata address state for HUBPREQ2/HUBPREQ3, split into low/high address registers and primary/secondary plus `_C` companion variants.
- Flip and surface-in-use state for HUBPREQ instances, including earliest-in-use tracking and flip interrupts.
- VM and TLB state through VMID, system aperture, L1 TLB control, and DMDATA VM control registers.
- QoS and prefetch/timing state through TTU, vblank, flip, nominal, per-line delivery, and destination-delta registers.
- Memory-power state for HUBPREQ/HUBPRET/cursor/DSCL/OBUF/CM blocks through `*_MEM_PWR_CTRL`, `*_MEM_PWR_STATUS`, and CM secondary memory power registers.
- Color pipeline state through CNVC pre-CSC matrices, CM post-CSC/gamut matrices, gamma/blend/shaper LUT indices/data/control, region tables, 3D LUT registers, HDR multiplier, dealpha, and coefficient-format registers.
- Diagnostic state through perfmon counter control/value macros and `*_TEST_DEBUG_INDEX/DATA`.

## Dependencies

This chunk depends on consumers treating the macro names and numeric offsets as an ABI-like contract with the ASIC register map. The header itself has no local include dependencies in this range, but practical use depends on:

- Adjacent offset-header chunks that define earlier HUBP0/HUBP1 and later DPP2/DPP3+ registers.
- Matching mask/shift headers for the same DCN 3.0.1 register families, because offsets alone are insufficient to construct bitfield values safely.
- AMD DRM display register-access helpers that accept an offset macro and `_BASE_IDX` value and translate them to the correct MMIO address.
- Generated naming conventions used elsewhere in the AMD display stack, such as instance suffixes `0`, `1`, `2`, `3` and perfmon numbering `8`, `9`, `10`, `11`.

## Risks

- Offset correctness is critical. Any incorrect numeric literal can make driver code read or write the wrong hardware register, which can cause display corruption, hangs, power-management failures, or misleading diagnostics.
- The repeated macro families are highly regular, so copy-generation or manual edit errors can be hard to spot in review. Instance suffix, addressBlock base address, and hex offset must remain synchronized.
- All visible `_BASE_IDX` values are `2`; if any register in this ASIC generation belongs to a different base index, this chunk would not reveal validation logic and the error would surface only in consumers or hardware behavior.
- CM register ranges are large and table-like. Missing one region macro or misordering RAMA/RAMB region offsets could break gamma, blend, shaper, or HDR programming paths while still compiling cleanly.
- DPP2 CM is cut off at the chunk boundary, so validating completeness requires the following chunk.

## Unresolved Cross-Chunk References

- Lines 2696-2713 continue an already-open HUBP2 block. The corresponding `addressBlock` comment and preceding HUBP2 macros are in the previous chunk.
- The full file prologue, include guards, generation metadata, and any top-level naming context are outside this chunk.
- DPP2 CM is incomplete at line 5219; continuation macros after `mmCM2_CM_SHAPER_RAMA_REGION_12_13_BASE_IDX` must be read from the next chunk.
- Later DPP2 perfmon and any DPP3/DPP4/DPP5 register instances are not visible here.
- Bitfield definitions for all registers are absent from this offset header chunk and must be correlated with companion mask/shift files.
