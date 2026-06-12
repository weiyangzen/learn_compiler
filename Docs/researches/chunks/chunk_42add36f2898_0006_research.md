# Chunk Research: chunk_42add36f2898_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 12406-14933

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 register shift/mask header. It defines preprocessor constants for bit shifts and bit masks used by AMDGPU display code when packing and unpacking hardware register fields. There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The requested range contains 2,110 `#define` lines: 1,054 `__SHIFT` macros and 1,056 `_MASK` macros. The two-extra mask count is explained by chunk boundaries: the first visible lines are the tail of `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, where three sibling shifts are before the chunk, and the final line cuts off before the matching `CM0_CM_BLNDGAM_RAMA_REGION_18_19__CM_BLNDGAM_RAMA_EXP_REGION19_NUM_SEGMENTS_MASK`.

The chunk starts in the tail of the `HUBPREQ2` block, covers `HUBPRET2`, `CURSOR0_2`, `DC_PERFMON9`, most of the instance-3 HUBP/HUBPREQ/HUBPRET/cursor/perfmon block, then moves into DPP0 conversion, cursor conversion, scaler, and color-management blocks. It ends mid-way through the `CM0_CM_BLNDGAM_RAMA_REGION_*` generated sequence.

## APIs And Data Defined

The exported API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field, usually already positioned at its target bit offset.

Major macro families visible in this chunk:

- `HUBPREQ2_*` tail: request-memory power status for DPTE/MPTE/META/PDE state, plus vblank and flip timing parameters such as VM group/request refcycle fields and chroma PTE/meta flip refcycle fields.
- `HUBPRET2_*`: hub return controls for DET buffer plane base, 3-to-2 packing disable, channel crossbar selection, DMROB/PIXCDC memory power controls and status, read-line interval/window registers, vblank/read-line interrupt mask/type/clear/status bits, and read-line value/status snapshots.
- `CURSOR0_2_*`: cursor enable/mode/TMZ/pitch/chunk controls, cursor surface address high/low, size, position, hot spot, stereo offsets, destination offset, cursor memory power controls/status, and DMDATA address/control/QoS/status/software data registers.
- `DC_PERFMON9_*`: display performance monitor counter control, second-stage control, per-counter state selection for counters 0-7, perfmon run/count-off control, interrupt/status/ack bits, and high/low counter-value readback fields.
- `HUBP3_*`: surface configuration, address/tiling configuration, primary/secondary luma and chroma viewport starts/dimensions, request-size configuration for luma/chroma swath/PTE/chunk/meta chunk sizes, hubp blank/reset/timeout/underflow controls, clock gating/status controls, VMPG config, debug registers, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ3_*`: surface pitch, VMID, primary/secondary luma/chroma surface and meta-surface addresses, TMZ/DCC surface controls, flip controls and interrupts, current/earliest in-use address readbacks, request expansion modes, TTU/QoS timing controls for surfaces and cursors, system aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal delivery timing fields, per-line delivery, cursor settings, reference-frequency conversion, memory power controls/status, and extra vblank/flip refcycle parameters.
- `HUBPRET3_*`, `CURSOR0_3_*`, and `DC_PERFMON10_*`: instance-3 equivalents of the HUBPRET2, CURSOR0_2, and DC_PERFMON9 field definitions.
- `CNVC_CFG0_*`: surface pixel format, alpha plane enable, format expansion/conversion/bypass/crossbar controls, floating-point bias/scale fields per RGB channel, color-keyer thresholds for ARGB channels, alpha 2-bit LUT, pre-dealpha/realpha, pre-CSC mode and matrix coefficients for normal and B paths, coefficient format, and pre-degamma selection.
- `CNVC_CUR0_*`: converted cursor control fields, cursor colors, and cursor floating-point scale/bias fields.
- `DSCL0_*`: scaler coefficient RAM tap select/data, scaler mode, tap counts, 2-tap controls, manual replicate control, horizontal/vertical scale ratios and initial phases for luma/chroma, black color, update/autocal control, overscan/blanking/recout/MPC sizes, line-buffer format/memory control/status, DSCL memory power controls/status, output-buffer control, and OBUF memory power control.
- `CM0_*`: color-management control, post-CSC matrices, gamut remap matrices, bias fields, GAMCOR PWL/LUT controls and RAM A/B region descriptors, and the beginning of BLNDGAM PWL/LUT RAM A descriptors.

## Control Flow

There is no runtime control flow in this chunk. The only visible ordering is the hardware-register database order:

1. Finish an already-open `HUBPREQ2` subsection.
2. Define instance-2 hub return, cursor, and perfmon fields.
3. Define instance-3 HUBP request/return, cursor, and perfmon fields.
4. Define DPP0 conversion, cursor conversion, scaler, and color-management fields.
5. Continue generated region tables for color PWL RAMs until the chunk boundary cuts off in the blend-gamma RAMA region sequence.

Runtime sequencing, polling, locking, interrupt handling, and register access live in consumer driver code. This header only supplies constants used by helpers that compose register writes or extract register-read fields.

## State And Data Effects

The chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate kernel state, or define mutable data.

The constants indirectly affect hardware state wherever consumer code uses them with AMD display register helpers. Errors in this chunk could affect:

- HUBP/HUBPREQ surface fetch setup, DCC/TMZ/security attributes, VM aperture/TLB behavior, TTU/QoS delivery timing, flip pending/interrupt semantics, and request memory power control.
- HUBPRET read-line/vblank interrupt programming and return-path memory power management.
- Cursor image addressing, sizing, placement, stereo offsets, cursor DMDATA programming, and cursor memory power behavior.
- DC performance counter setup, state selection, interrupt status/ack handling, and high/low counter readback.
- DPP0 pixel conversion, pre-CSC/pre-degamma/alpha handling, cursor conversion, scaler coefficients/ratios/line-buffer state, and color-management LUT/PWL programming.

Because this is a shift/mask header, correctness depends on matching offsets from `dcn_3_1_2_offset.h` and on the consumer using the right ASIC-family register tables for DCN 3.1.2.

## Dependencies

Visible and inferred dependencies:

- The paired register offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the MMIO register offsets corresponding to these field definitions.
- AMD display code includes generated ASIC register headers through DCN register-list structures and register-access helpers; those consumers expect the macro names here to match their `REG_FIELD`, `FD`, or generated table entries exactly.
- SOC15/AMDGPU register access helpers supply the actual read/modify/write behavior; this file provides only masks and shifts.
- The definitions are derived from an external AMD hardware register database. Local source inspection can verify naming and internal pattern consistency, but not the silicon truth of any bit assignment.
- Instance naming links separate chunks: `HUBPREQ2`/`HUBPRET2`/`CURSOR0_2` are continuations from earlier instance-2 blocks, while instance-3 definitions must align with adjacent chunks that define other instance-3 or DPP0 fields.

## Risks And Invariants

- Boundary risk: line 12406 begins after the first three `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS` shift macros. The masks for DPTE, MPTE, and META are visible in this chunk, but their shifts are immediately before it.
- Boundary risk: line 14933 ends before the final mask for `CM0_CM_BLNDGAM_RAMA_REGION_18_19`, and the remaining BLNDGAM RAMA/RAMB region macros continue after this chunk.
- Shift/mask pairs must remain synchronized. A correct mask with a wrong shift, or vice versa, will corrupt read/modify/write field packing.
- Several macros describe write-clear or status-style interrupt fields, such as HUBPRET read-line/vblank interrupts, HUBPREQ surface-flip interrupts, DC_PERFMON interrupt ack/status fields, and DSCL/CM update-pending fields. The header does not encode access semantics, so consumers must know whether fields are read-only, write-one-to-clear, latched, or shadowed.
- The blocks are highly repetitive across instances 2 and 3 and across RGB/RAMA/RAMB region tables. Generation or merge errors are easy to miss because most symbols differ only by instance number, channel letter, RAM bank, or region index.
- Many fields use high-bit masks such as `0x80000000L` or full-width `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations to avoid signed-extension or truncation problems in local calculations.
- Color-management region macros encode packed pairs of LUT offset and segment count fields. Incorrect region indexing can produce broken gamma/blend-gamma PWL programming even when individual masks look structurally valid.
- Macro namespace is global after inclusion. Mixing incompatible ASIC-family headers in one translation unit can cause duplicate names or accidentally use a DCN 3.1.2 field layout with a different generation's register offset.

## Unresolved Cross-Chunk References

- The start of `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, including `REQ_DPTE_MEM_PWR_STATE__SHIFT`, `REQ_MPTE_MEM_PWR_STATE__SHIFT`, and `REQ_META_MEM_PWR_STATE__SHIFT`, is before this chunk.
- Earlier `HUBPREQ2` surface, TTU/QoS, VM, prefetch, nominal, and memory-power-control fields are outside this range.
- The rest of `CM0_CM_BLNDGAM_RAMA_REGION_18_19` and subsequent BLNDGAM RAMA/RAMB region tables continue after line 14933.
- File-level include guards, license text, earlier register blocks, later register blocks, and the final `#endif` are outside this chunk.
- Runtime consumers that program these fields are not visible here; sequencing requirements, shadow-update rules, delay/poll loops, IRQ routing, and lock ordering must be recovered from the display driver code and hardware documentation.
- Offset-to-field alignment with `dcn_3_1_2_offset.h` is unresolved in this chunk-only view and must be checked during the final per-file merge or broader file research.
