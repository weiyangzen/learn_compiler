# Chunk Research: chunk_30b1528a112c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 2691-5207

## Scope

This chunk is a middle slice of the generated AMD DCN 3.1.6 register offset header. It contains C preprocessor `#define` constants for MMIO register offsets and companion `*_BASE_IDX` selector macros. It is not executable code and does not define functions, structs, or runtime data.

The range starts inside an existing DCN VM register family, at `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, and ends inside the DPP1 color-management shaper RAMB region list at `regCM1_CM_SHAPER_RAMB_REGION_16_17`. The include guard, earlier display/audio/DCN blocks, and the continuation of DPP1 CM plus later DPP instances are outside this chunk.

Within this range there are 2,393 `#define` lines: 1,197 register-offset macros and 1,196 `*_BASE_IDX` macros. The one visible mismatch is caused by the chunk ending on `regCM1_CM_SHAPER_RAMB_REGION_16_17`; its `regCM1_CM_SHAPER_RAMB_REGION_16_17_BASE_IDX` appears immediately after the chunk at line 5208.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU DCN resource and DMUB code. The usual pattern is:

- `reg<REGISTER_NAME>`: an offset value, such as `0x060a`.
- `reg<REGISTER_NAME>_BASE_IDX`: an index into the DCN base segment table, usually `2` for this chunk.

Consumers combine these with macros such as `BASE(reg..._BASE_IDX) + reg...` in `dcn316_resource.c` and `dmub_dcn316.c` to populate register-address tables.

Major register families visible in this chunk:

- Tail of DCN VM context/fault offsets: context 15 page table end high/low, default address high/low, VM fault control/status, and fault address high/low. These continue a VM block from the previous chunk.
- `DC_PERFMON6`: DCHUBBUB performance counter control/state/value registers, using address block `dce_dc_dchubbubl_dchubbub_dcperfmon_dc_perfmon_dispdec` and base address comment `0x1534`.
- HUBP pipe instances 0-3: `HUBP0` through `HUBP3` define surface config, address/tiling config, primary/secondary viewport registers for luma/chroma, request sizing, hubp control/clock, VMPG, debug, and clock measurement windows. Pipe instance base comments step by `0x370`: `0x0`, `0x370`, `0x6e0`, `0xa50`.
- HUBPREQ pipe instances 0-3: `HUBPREQ0` through `HUBPREQ3` define pitch, VMID settings, primary/secondary surface and metadata addresses, flip controls and interrupts, current/earliest in-use address latches, expansion modes, TTU/QoS controls, VM aperture and L1 TLB controls, blanking/destination/prefetch/vblank/nominal delivery parameters, cursor settings, DCC controls, UCLK pstate forcing, and flip parameter sets.
- HUBPRET pipe instances 0-3: `HUBPRET0` through `HUBPRET3` define DET/read-return control, crossbar and plane packing related controls, memory power control/status, and read-line status.
- Cursor pipe instances 0-3: `CURSOR0_0` through `CURSOR0_3` define cursor control, position, hot spot, size, surface address high/low, pitch, color, settings, and DMDATA software data registers.
- HUBP-local performance monitors: `DC_PERFMON7` through `DC_PERFMON10` cover pipe-local hubp performance counter controls and values. `DC_PERFMON11` covers the DPP0 performance monitor later in the chunk.
- DPP0 blocks: `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, `DPP_TOP0`, and `DC_PERFMON11`.
- DPP1 partial blocks: `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, and the first 229 `CM1` register offsets through `CM_SHAPER_RAMB_REGION_16_17`.

Notable DPP0/DPP1 register groups:

- CNVC config registers: surface pixel format, format control, floating-point bias/scale, color keyer channels, alpha LUT, pre-dealpha, pre-degamma, pre-real-alpha, pre-CSC matrices and coefficient format.
- CNVC cursor registers: cursor conversion control, color entries, and floating-point scale/bias.
- DSCL registers: scaler coefficient RAM access, scaler modes/taps, filter scale/init values for luma/chroma, black color, update/autocal, overscan, OTG blanking, RECOUT/MPC sizing, line-buffer format/memory, and scaler/output buffer memory power.
- CM registers: control, bias, gamut remap, post CSC, gamma correction LUT and region descriptors, blending gamma LUT and region descriptors, HDR multiplier, memory power control/status, dealpha, coefficient format, shaper LUT and region descriptors, 3D LUT support for DPP0, and test debug registers.
- DPP top registers: DPP control, soft reset, CRC values/control, and host read control.

## Control Flow

There is no local runtime control flow. The file is preprocessor data.

The effective control flow is in consumers that expand register-list macros:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header, defines `BASE`, `SR`, `SRI`, and related macros, then builds static register tables for DPPs, HUBPs, OPPs, OPTCs, HUBBUB, and other DCN hardware objects.
- The same DCN316 resource file instantiates DPP register tables with `DPP_REG_LIST_DCN30(id)` for ids 0-3. This chunk supplies DPP0 and DPP1 offsets needed by those macro expansions; DPP2/DPP3 are later in the source file.
- The DCN316 resource file instantiates HUBP register tables with `HUBP_REG_LIST_DCN30(id)` for ids 0-3 and HUBP masks with `HUBP_MASK_SH_LIST_DCN31(...)`. This chunk supplies the offset side for HUBP/HUBPREQ/HUBPRET/CURSOR instances 0-3.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this header and builds DMUB service register offsets through `REG_OFFSET_EXP(reg_name)`.

The chunk therefore affects runtime behavior indirectly: wrong constants here cause consumers to read or write the wrong MMIO addresses, but the branch decisions, polling loops, update ordering, and locking behavior are outside the chunk.

## State And Data Effects

The macros themselves have no storage or side effects. When consumed by display driver code, they address hardware state in several major DCN pipeline domains:

- VM and fault state: DCN VM page table end/default address and fault status/address registers identify virtual-memory boundaries and fault reporting.
- Surface fetch state: HUBP/HUBPREQ offsets program pixel format, tiling, viewport geometry, request sizes, pitches, surface addresses, metadata addresses, DCC settings, TMZ flags, VMID settings, and flip controls.
- Timing and QoS state: HUBPREQ destination, blanking, prefetch, vblank, nominal, per-line delivery, TTU, QoS, and UCLK pstate registers drive memory-fetch scheduling and delivery timing.
- Cursor state: cursor position, hot spot, dimensions, surface address, pitch, colors, DMDATA, and conversion settings are exposed for each of four pipes.
- Return/read state: HUBPRET offsets expose DET buffer, read-return/crossbar controls, memory power state, and read-line status.
- DPP conversion/scaling/color state: CNVC, DSCL, CM, and DPP_TOP registers shape input conversion, cursor conversion, scaling filters, line-buffer/output-buffer state, gamut/post-CSC transforms, gamma correction, blend gamma, HDR multiplication, shaper LUTs, 3D LUTs, memory power, debug, and CRC/top-level DPP controls.
- Performance-monitor state: `DC_PERFMON6` through `DC_PERFMON11` offsets select events, control counters, and read counter values for DCHUBBUB, HUBP, and DPP blocks.

The offsets are mostly sequential within each block and are instance-offset copies of the same logical register set. For example HUBP/HUBPREQ/HUBPRET/CURSOR instances use the same register names with numeric instance prefixes and different base-address comments.

## Dependencies

- This header depends on the surrounding include guard `_dcn_3_1_6_OFFSET_HEADER`, which is declared before this chunk and closed after the full file.
- Field masks and shifts are not in this chunk. Consumers pair these offsets with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`.
- The base-index values depend on DCN316 base segment definitions in consumers, such as `DCN_BASE__INST0_SEG0` through `DCN_BASE__INST0_SEG5` in `dcn316_resource.c` and `dmub_dcn316.c`.
- The macro naming scheme depends on resource helper macros such as `SRI(reg_name, block, id)`, `SR`, and `REG_OFFSET_EXP`. For instance `SRI(DCSURF_PRIMARY_SURFACE_ADDRESS, HUBPREQ, 0)` resolves to `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS_BASE_IDX` and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`.
- HUBP field use depends on hubp register and mask-list macros in DCN hubp headers, especially DCN31/DCN30 lists that reference `HUBP0_*`, `HUBPREQ0_*`, and `HUBPRET0_*` names as templates for all instances.
- DPP field use depends on `dcn30_dpp.h`, where `DPP_REG_LIST_DCN30(id)` references `CM`, `CNVC_CFG`, `CNVC_CUR`, `DSCL`, `DPP_TOP`, and `CURSOR0_` macro families supplied in this chunk for DPP0/DPP1.
- Register meanings depend on AMD DCN hardware specifications. This offset header only provides addresses, not access rules, legal values, field encodings, sequencing requirements, or volatile status semantics.

## Risks And Invariants

- Offset/base-index pairs must stay paired. A missing or wrong `*_BASE_IDX` changes the final MMIO address even if the register offset is correct.
- The chunk boundary splits logical definitions. The start omits earlier DCN VM context macros and the end omits the `BASE_IDX` for `regCM1_CM_SHAPER_RAMB_REGION_16_17`, plus the remaining DPP1 shaper, 3D LUT, and debug registers.
- Generated instance patterns are an invariant. HUBP/HUBPREQ/HUBPRET/CURSOR instances 0-3 should remain structurally aligned; accidental edits to one instance can create pipe-specific failures that are difficult to trace.
- DPP0 and DPP1 CM blocks are large repeated LUT/register families. Missing one region descriptor, swapping RAMA/RAMB, or mixing channel suffixes `_R`, `_G`, and `_B` could corrupt color programming without compile-time errors.
- Several register names represent latch/status registers (`SURFACE_INUSE`, `SURFACE_EARLIEST_INUSE`, `HUBPRET_READ_LINE_STATUS`, memory power status, perf counter values). Treating them like ordinary writable config registers in consumers would be risky, but access permissions are not documented here.
- Surface address and metadata address registers are split high/low and luma/chroma. Consumers must preserve correct order and pairing to avoid fetching the wrong memory surface.
- Flip, update-lock, DCC, TMZ, VMID, pstate-force, and QoS registers affect display correctness, security attributes, power behavior, and memory scheduling. Wrong offsets can surface as blank screens, underflow, hangs, corruption, or fault storms.
- These macros are global preprocessor names. Including multiple ASIC offset headers in one translation unit can collide if they define the same `reg...` names with different values.
- Manual edits to this generated file are high risk unless synchronized with the corresponding `dcn_3_1_6_sh_mask.h`, resource macro lists, and the hardware register source used to generate the header.

## Unresolved Cross-Chunk References

- Earlier chunks define the include guard, the start of the DCN VM block, and all register families before `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`.
- The `regDCN_VM_CONTEXT15_*` and fault macros at the start of this range are only the tail of a larger VM context/fault register group; context 0-14 definitions and earlier context 15 fields are outside this chunk.
- The next line after this chunk defines `regCM1_CM_SHAPER_RAMB_REGION_16_17_BASE_IDX`; later lines continue DPP1 CM with remaining shaper RAMB regions, memory power 2, 3D LUT, and test debug registers.
- DPP2/DPP3 CNVC/DSCL/CM/DPP_TOP/perfmon offsets are not in this chunk, although `dcn316_resource.c` creates DPP register tables for ids 0-3.
- The shift/mask definitions that explain each register field are in `dcn_3_1_6_sh_mask.h`, not this offset header.
- Runtime users that determine legal programming order, locking, polling, and read-modify-write behavior live in DCN HUBP, DPP, resource, hwseq, and DMUB code outside this chunk.
