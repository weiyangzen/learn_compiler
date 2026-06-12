# Chunk Research: chunk_8e748e4fdaf6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 2679-5243

## Scope

This chunk is a generated-style AMD DCN 2.0 register offset header segment. It contains preprocessor constants only: `#define` names for memory-mapped register offsets and matching `*_BASE_IDX` constants. There are no C declarations, functions, structs, enums, expressions with side effects, or executable statements in this range.

The range starts inside the `HUBPREQ1` block: line 2679 is only `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB_BASE_IDX`, while the corresponding offset define is above this chunk. The range ends inside the `DPP1` color-management block at `mmCM1_CM_SHAPER_LUT_WRITE_EN_MASK_BASE_IDX`; later CM1 registers, if any, are outside this chunk.

Within the requested range there are 2,409 `#define mm...` lines: 1,204 register offset macros and 1,205 `*_BASE_IDX` macros. The extra base-index line is caused by the partial register pair at the chunk start. All visible `*_BASE_IDX` values are `2`.

## APIs And Data Defined

This header's API is macro-based. Downstream driver code includes the header and uses these symbols as stable names for register offsets passed to AMDGPU/DC register access helpers and register-list tables. The numeric values are register offsets, not runtime-computed addresses.

Visible macro families:

- `mmHUBPREQ1_*`: trailing portion of HUBP request programming for pipe 1, including VM context control, TLB control, blanking/destination/prefetch/vblank/flip timing parameters, nominal delivery parameters, cursor delivery settings, reference-to-pixel frequency, DRQ limit, and HUBPREQ memory power control/status. The visible offset range is `0x0720..0x073e`, with the first visible line being a dangling base-index macro for the prior `PROTECTION_FAULT_ADDR_LSB` register.
- `mmHUBP2_*` through `mmHUBP5_*`: HUBP surface/viewport/request-size/control/clock/measurement-window offsets for pipes 2-5.
- `mmHUBPREQ2_*` through `mmHUBPREQ5_*`: full HUBPREQ request-side register sets for pipes 2-5. These include surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, flip/queue/pacing/in-use tracking, TTU/QoS controls, VM aperture/page-table/protection-fault registers, destination/vblank/flip/nominal delivery timing, cursor delivery, and memory power control/status.
- `mmHUBPRET1_*` through `mmHUBPRET5_*`: HUBPRET control, memory power, read-line control/value/status, and interrupt offsets.
- `mmCURSOR0_1_*` through `mmCURSOR0_5_*`: cursor plane register offsets for HUBP instances 1-5, including cursor control, surface address high/low, size, position, hot spot, stereo control, destination offset, memory power, and DMDATA registers.
- `mmDC_PERFMON8_*` through `mmDC_PERFMON13_*`: DC performance monitor control/state/current-value/high/low offsets. PERFMON8-12 are associated with HUBP blocks; PERFMON13 is associated with DPP0.
- `mmHUBPXFC1_*` through `mmHUBPXFC5_*`: HUBP XFC control, XBUF read base addresses, pitch, delay configuration, underflow status, slave VTG/scaler configuration, and MPC configuration offsets.
- `mmDPP_TOP0_*` and `mmDPP_TOP1_*`: DPP top-level control, soft reset, CRC value/control, and host-read control offsets.
- `mmCNVC_CFG0_*` and `mmCNVC_CFG1_*`: converter surface pixel format, format control, floating-point bias/scale, color keyer, and alpha LUT offsets.
- `mmCNVC_CUR0_*` and `mmCNVC_CUR1_*`: DPP-side cursor color/control/scale-bias offsets.
- `mmDSCL0_*` and `mmDSCL1_*`: scaler coefficient RAM, mode/tap control, manual replication, horizontal/vertical scale ratios and initial phases, recout/viewport start and size, clamp, autocal, debug, and memory power offsets.
- `mmCM0_*`: complete-looking DPP0 color-management register sequence from `CM_CONTROL` through `CM_TEST_DEBUG_DATA`.
- `mmCM1_*`: partial DPP1 color-management register sequence from `CM_CONTROL` through `CM_SHAPER_LUT_WRITE_EN_MASK` at the end of the chunk.

## Address Block Inventory

The chunk enumerates repeated instance blocks. Important visible address-block comments and first/last register offsets are:

- Continued prior block before line 2679: `mmHUBPREQ1_DC_VM_CONTEXT0_CNTL=0x0720` through `mmHUBPREQ1_HUBPREQ_MEM_PWR_STATUS=0x073e`.
- `dce_dc_dcbubp1_dispdec_hubpret_dispdec`, base `0x370`: `mmHUBPRET1_HUBPRET_CONTROL=0x0748` through `mmHUBPRET1_HUBPRET_READ_LINE_STATUS=0x0751`.
- `dce_dc_dcbubp1_dispdec_cursor0_dispdec`, base `0x370`: `mmCURSOR0_1_CURSOR_CONTROL=0x0754` through `mmCURSOR0_1_DMDATA_SW_DATA=0x0764`.
- `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, base `0x1de4`: `mmDC_PERFMON8_PERFCOUNTER_CNTL=0x0779` through `mmDC_PERFMON8_PERFMON_LOW=0x0781`.
- `dce_dc_dcbubp1_dispdec_hubpxfc_dispdec`, base `0x370`: `mmHUBPXFC1_HUBP_XFC_CNTL=0x0785` through `mmHUBPXFC1_HUBP_XFC_MPC_CONFIG=0x0793`.
- DCBUBP instances 2-5 repeat the same HUBP, HUBPREQ, HUBPRET, CURSOR0, PERFMON, and HUBPXFC layout at bases `0x6e0`, `0xa50`, `0xdc0`, and `0x1130`; associated perfmon bases are `0x2154`, `0x24c4`, `0x2834`, and `0x2ba4`.
- `dce_dc_dpp0_dispdec_*` blocks use base `0x0` for DPP top/CNVC/CNVC cursor/DSCL/CM and base `0x3890` for DPP0 perfmon. Visible DPP0 offsets run from `mmDPP_TOP0_DPP_CONTROL=0x0cc5` through `mmDC_PERFMON13_PERFMON_LOW=0x0e2c`.
- `dce_dc_dpp1_dispdec_*` blocks use base `0x5ac` for DPP top/CNVC/CNVC cursor/DSCL/CM. Visible DPP1 offsets run from `mmDPP_TOP1_DPP_CONTROL=0x0e30` through `mmCM1_CM_SHAPER_LUT_WRITE_EN_MASK=0x0f1a`.

The visible register offset values are monotonically increasing across the chunk, with intentional gaps between hardware sub-blocks.

## Control Flow

There is no local control flow. The only "flow" is structural ordering of register definitions:

1. The chunk finishes a HUBPREQ1 register sequence.
2. It completes the remaining DCBUBP1 sub-blocks after HUBPREQ1.
3. It defines repeated DCBUBP2-DCBUBP5 register families in a consistent per-instance order: HUBP, HUBPREQ, HUBPRET, CURSOR0, DC perfmon, HUBPXFC.
4. It moves into DPP0 blocks: DPP top, CNVC config, CNVC cursor, DSCL, CM, and DPP perfmon.
5. It starts DPP1 blocks: DPP top, CNVC config, CNVC cursor, DSCL, and part of CM.

Runtime driver control flow is outside this chunk. Consumers select these macro names through register tables, generated `reg` structs, or direct read/write helper calls elsewhere in the AMD display driver.

## State And Data Effects

This chunk mutates no state. The macros have compile-time effects only: they provide symbolic constants that become integer literals after preprocessing.

The hardware state affected by consumers of these macros is broad:

- HUBP/HUBPREQ/HUBPRET macros address display fetch state, VM/page-table state, surface and metadata addresses, flip and pacing state, timing-driven request scheduling, and memory power state.
- CURSOR macros address cursor image location, format/control, placement, stereo behavior, and cursor/DMDATA power or QoS state.
- HUBPXFC macros address XFC buffer reads, delay tuning, underflow status, slave timing/scaler inputs, and MPC interface configuration.
- DPP/CNVC/DSCL/CM macros address pixel format conversion, cursor conversion colors, scaling filter coefficients and viewport geometry, color-space conversion, gamut remap, de-gamma/blend-gamma LUTs, HDR multiplier, shaper LUTs, coefficient format, and DPP memory power.
- PERFMON macros address performance counter configuration and readback state.

Because these are raw offsets, wrong constants can cause driver code to read or write the wrong hardware register with no type-level protection.

## Dependencies

This file depends on the broader AMDGPU DC register-header ecosystem:

- Register field mask/shift headers for DCN 2.0 are required by consumers to interpret bitfields within the offsets defined here.
- AMD display driver register access helpers and generated register-list structures consume `mm...` offset macros and `*_BASE_IDX` macros together.
- The repeated instance naming convention depends on related headers that map block instances to logical pipes and provide corresponding masks/shifts.
- The numeric values depend on the DCN 2.0 ASIC register specification or generator that produced this header.

No standard library or Linux kernel APIs are directly referenced inside the chunk.

## Risks And Invariants

- Chunk boundaries are not semantic C boundaries. Line 2679 is an orphan `*_BASE_IDX` for a register whose offset macro is above the range; the CM1 block continues beyond the range boundary.
- Every complete visible register offset macro is expected to be paired with a `*_BASE_IDX` macro immediately after it. Automated edits must preserve this pairing and the base index value.
- Instance repetition is an invariant. HUBPREQ2-5, HUBPRET1-5, CURSOR0_1-5, HUBPXFC1-5, DSCL0-1, CNVC0-1, DPP_TOP0-1, and CM0-1 should remain aligned by relative register role across instances.
- Offset monotonicity and gaps are meaningful. Gaps separate hardware sub-blocks or reserved addresses; compaction or renumbering would corrupt the hardware map.
- The `mmDC_PERFMON*` numbering does not match the local pipe number one-to-one in an obvious way in this chunk: HUBP1 uses PERFMON8, HUBP2 uses PERFMON9, up through HUBP5 using PERFMON12, while DPP0 uses PERFMON13. Consumers must use the generated names, not derive perfmon IDs ad hoc from pipe numbers.
- CM register sequences contain many channel-specific and RAM-bank-specific LUT controls. Manual changes risk swapping color channels, RAM A/B banks, or region indices.
- Since this is likely generated vendor data, the safest modification path is to update the source register database/generator and regenerate companion offset/mask/shift headers together.

## Unresolved Cross-Chunk References

- The address-block comment and offset macro immediately before line 2679 are outside this chunk; only the trailing base-index macro for `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB` is visible here.
- Earlier portions of HUBPREQ1, HUBP0/HUBPREQ0/HUBPRET0/CURSOR0_0/HUBPXFC0, and likely DCBUBP0/DC perfmon blocks are outside this range.
- The DPP1 CM block continues after line 5243. This chunk ends at `mmCM1_CM_SHAPER_LUT_WRITE_EN_MASK_BASE_IDX`, so later CM1 registers must be checked in the next chunk before comparing CM1 completeness against CM0.
- Bitfield definitions for all registers are outside this chunk, likely in sibling mask/shift headers.
- Runtime users that build DCN 2.0 register tables or issue register reads/writes are outside this header range.
- The generator or authoritative ASIC register database used to produce these offsets is not visible here.
