# Chunk Research: chunk_52fe978c6859_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 12384-14898

## Scope

This chunk is a generated-style AMD DCN 3.0.1 register shift/mask header segment. It contains C preprocessor constants only: `...__SHIFT` bit-position macros and paired `..._MASK` bit-field masks for memory-mapped display registers. There are no functions, structs, enums, storage definitions, or executable statements in the range.

The range starts inside the tail of the `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` register field definitions, continues through HUBP request/return, cursor, HUBP perfmon, DPP top, CNVC, DSCL scaler, and the large `CM0` color-management block, then ends inside `DC_PERFMON10_PERFCOUNTER_STATE`.

## APIs And Data Defined

- The chunk defines 2,117 macros. Each visible API is a compile-time field descriptor used by register helper code to shift, mask, compose, and decode DCN register values.
- `HUBPREQ3` tail fields define request-side memory power force/disable/state fields for DPTE, MPTE, metadata, and PDE memories, plus vblank/flip timing parameters for VM/PTE/meta request groups.
- `HUBPRET3` fields cover return-side DET buffer control, 3-to-2 packing, component crossbar source selection, DET/DMROB/PIXCDC memory power controls and status, read-line windows, vblank/read-line interrupt masks/types/clears/status bits, line-value snapshots, and read-line status.
- `CURSOR0_3` fields define cursor enable/mode/TMZ/pitch/rotation bypass/lines-per-chunk/perfmon bits, cursor surface address high/low, size, position, hot spot, stereo control, destination offset, cursor memory power, DisplayPort metadata address/control/QoS/status, and software metadata data injection.
- `DC_PERFMON9` fields define HUBP-side performance counter control, counter control 2, per-counter state selectors, perfmon global control, perfmon clock/run-enable controls, counter-value interrupt/misc controls, and high/low counter value access.
- `DPP_TOP0` fields define DPP clock gating, DPP disable/status, gating delay, debug mux selection, soft reset bits for CNVC/DSCL/CM/DMUX blocks, CRC values and control, and host-read pipe selection.
- `CNVC_CFG0` fields define converter pixel format, alpha/expansion behavior, color-depth/denorm/clamp/format controls, FP bias/scale per channel, color-keyer enable/selection/alpha/R/G/B values, 2-bit alpha LUT entries, pre-dealpha, pre-CSC mode and A/B matrix coefficients, coefficient format, pre-degamma, and pre-realpha mode.
- `CNVC_CUR0` fields define cursor overlay control, enable/mode/expansion/premultiplied-alpha settings, cursor color entries, and FP scale/bias for cursor conversion.
- `DSCL0` fields define scaler coefficient RAM tap selection/data, mode and tap controls, two-tap hardcoded/sharp controls, manual replication, luma/chroma horizontal and vertical scale ratios and initial phases, bottom-field phases, black color, update pending, autocalibration, overscan, OTG blanking, recout/MPC dimensions, line-buffer format and partitioning, line-buffer/scaler/OBUF memory power controls and status, and OBUF behavior.
- `CM0` fields dominate the chunk. They define color-module bypass/update state, post-CSC mode and A/B matrices, gamut remap mode and A/B matrices, bias values, gamma-correction controls and LUT access, PWL RAMA/RAMB start/slope/base/end/offset/region descriptors, blender-gamma controls and PWL RAMA/RAMB descriptors, HDR multiplier coefficient, CM memory power controls/status, dealpha and coefficient format, shaper controls/offsets/scales/LUT access/write mask, shaper RAMA/RAMB descriptors, second-stage shaper/3DLUT memory power, 3DLUT mode/index/data/read-write controls/output normalization/output offsets, and CM test-debug index/data.
- `DC_PERFMON10` begins at the end of the chunk and defines DPP-side perf counter control and control-2 fields plus the first part of `PERFCOUNTER_STATE`.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow reaches these constants indirectly when AMDGPU DCN 3.0.1 display code programs display pipes, cursors, scaling, color conversion, gamma/shaper/3DLUT tables, memory power states, interrupts, CRCs, and performance counters through register helper macros.

The visible field families imply several hardware programming sequences, but those sequences are not encoded here. Examples include index/data/control flows for gamma, blender-gamma, shaper, 3DLUT, scaler coefficient RAM, debug registers, and metadata software data; update-pending/current fields for double-buffered color/scaler state; and interrupt clear/status flows for HUBPRET read-line/vblank and perfmon counter events.

## State And Data Effects

- This header segment allocates no runtime storage and mutates no state by itself.
- The macros are state-critical indirectly. A wrong shift or mask can corrupt adjacent bits in a register write, cause a readback field to be decoded incorrectly, or program a different hardware behavior than the caller intended.
- The file represents bit-level state for multiple DCN pipeline blocks: HUBP request/return power and timing state, cursor state, metadata state, perfmon state, DPP reset/CRC/host-read state, converter state, scaler state, and extensive color-management LUT/matrix/PWL state.
- Many fields have explicit paired desired/current or pending/status semantics, such as `CM_POST_CSC_MODE` versus `CM_POST_CSC_MODE_CURRENT`, `CM_GAMCOR_MODE` versus current bits, `SCL_COEF_RAM_SELECT` versus current/readback bits, `CM_UPDATE_PENDING`, and `SCL_UPDATE_PENDING`.
- LUT/index/data surfaces are stateful even though represented as plain masks. Correct consumers must coordinate index selection, data writes, color/channel masks, RAM selection, read selection, and enable bits according to hardware ordering.
- Memory power fields consistently expose force/disable controls and state readbacks for sub-block memories such as HUBPREQ request memories, HUBPRET DET/DMROB/PIXCDC, cursor, DSCL LUT/LB/OBUF, CM gamma/degamma/gamut/ROM memories, shaper, and HDR 3DLUT.

## Dependencies

- This chunk depends on the rest of `dcn_3_0_1_sh_mask.h` for complete field coverage, include guards, and adjacent register families.
- Register addresses are not defined here. Consumers need the matching DCN 3.0.1 offset header, typically `dcn_3_0_1_offset.h`, to pair these masks/shifts with MMIO offsets.
- Register helper macros and field-access patterns live outside the chunk in AMD display code, such as generated register lists, `REG_SET`/`REG_UPDATE`-style helpers, and block-specific register structs.
- Semantic constraints such as legal enum values, write-one-to-clear behavior, read-only status bits, double-buffer update timing, and required polling/ordering are not described in this generated mask file; they must come from hardware specs and consuming driver code.
- Functional consumers are spread across HUBP, cursor, DPP top, CNVC, DSCL, CM/color pipeline, perfmon, CRC, power-management, and debug paths in the AMDGPU DC display stack.

## Risks And Invariants

- The chunk starts after the `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` register comment and after some fields from that register may have already begun in the previous chunk. A merged per-file report must join the boundary before treating the register as complete.
- The chunk ends partway through `DC_PERFMON10_PERFCOUNTER_STATE`; later state masks and the rest of the `DC_PERFMON10` perfmon block continue after this range.
- Shift/mask pairs must remain numerically consistent. A mask width or position that does not match its shift can silently damage unrelated register fields during read-modify-write operations.
- Repeated matrix and PWL region families are highly regular. Manual edits risk breaking one channel, RAM bank, or region pair while leaving neighboring generated entries apparently valid.
- Several controls expose indirect RAM programming. Using the masks without the correct index/data/write-enable/read-select ordering can write the wrong LUT entry or read stale data.
- Status and clear fields share registers with enable/type/mask fields in interrupt/perfmon blocks. Consumers must avoid preserving or setting clear/ack bits accidentally during generic read-modify-write updates.
- `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and signed-C literal behavior can be sensitive to type promotion in nonstandard helper code, even though Linux register macros normally handle these constants as unsigned register values.

## Unresolved Cross-Chunk References

- The beginning of `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` is before line 12384.
- Earlier `HUBPREQ3` nominal, delivery, cursor, reference-frequency, and DRQ-limit fields are before this chunk and provide context for the visible vblank/flip timing tail.
- The remainder of `DC_PERFMON10_PERFCOUNTER_STATE` and subsequent `DC_PERFMON10` perfmon control/value fields are after line 14898.
- Equivalent instance blocks for other pipes, such as neighboring HUBPREQ/HUBPRET/CURSOR/DPP/CNVC/DSCL/CM instances, are outside this chunk and are needed to verify generated symmetry across all DCN pipes.
- The matching offset macros, register access tables, enum/value definitions, and runtime programming sequences are outside this source slice.
