# Chunk Research: chunk_6006dc464e75_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 17386-19881

## Scope

This chunk is a middle slice of the generated GC 11.0.0 register shift/mask header. It is data-only C preprocessor content: there are no structs, enums, functions, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts inside the `CP_HQD_PQ_CONTROL` register definition, after earlier `*_SHIFT` lines and the first two masks were already emitted in the previous chunk. It then covers compute queue descriptor fields, TCP watchpoint fields, GDS/GWS/OA fields, GUS arbitration/QoS fields, and the start of the GFX/DB/PA/CB graphics register fields. The range ends inside `PA_SC_VPORT_SCISSOR_9_BR`, after only `BR_X__SHIFT`; the remaining `BR_Y__SHIFT`, `BR_X_MASK`, and `BR_Y_MASK` are outside this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` constants give the bit position for a register field. `*_MASK` constants give the already-shifted bit mask, usually as a 32-bit hex literal with an `L` suffix.
- The chunk contains 2,158 visible `#define` directives. One register, `PA_SC_VPORT_SCISSOR_9_BR`, is only partially visible because the requested line range stops after its first shift macro.
- These macros are consumed by token-pasting helpers such as `REG_FIELD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, `REG_SET_FIELD(...)`, and `REG_GET_FIELD(...)`, where callers pass the register and field names rather than spelling these macros directly.

Major visible register families include:

- CP/HQD queue and MQD fields: `CP_HQD_PQ_CONTROL` continuation masks, IB/IQ control and pointers, dequeue request/status, DMA/AQL/EOP offload, semaphore/message fields, atomic preop values, HQ scheduler/status/control, `CP_MQD_CONTROL`, EOP base/control/pointers/events, context-save and suspend offsets, GDS resource state, HQD error bits, AQL control, PQ write pointers, and DDID counters.
- `gc_tcpdec` watchpoint fields: `TCP_WATCH0` through `TCP_WATCH3` high/low address registers and watchpoint control masks for valid, read/write, atomic, VMID, mask, and address-type fields.
- `gc_gdspdec` fields: `GDS_VMID0-15_BASE`, `GDS_VMID0-15_SIZE`, `GDS_GWS_VMID0-15`, `GDS_OA_VMID0-15`, `GDS_GWS_RESET0`, `GDS_GWS_RESET1`, `GDS_GWS_RESOURCE_RESET`, OA reset masks, CS/GFX context-switch status and counters, PS/GS counters, and `GDS_MEMORY_CLEAN`.
- `gc_gusdec` fields: IO and DRAM combine flush controls, read/write priority aging, coefficients, queueing, fixed priority, urgency, quantum tables, group burst, SDP arbitration, VC priority, credits, tag/VCC/VCD reserves, request control, misc controls, latency sampling, error status, `GUS_MISC2`, SDP enable, L1 channel/SA counters, `GUS_MISC3`, and write-response FIFO control.
- `gc_gfxdec0` fields: DB render/count/depth/stencil/Z/HTILE/RMI registers, texture address broadcast base, coherent destination bases, PA window/screen/generic/viewport scissors, clip rectangles, edge rules, hardware screen offset, and CB target/shader masks.

## Control Flow

There is no runtime control flow in this chunk. The macros affect execution only after other C code includes this header and uses them to pack, update, or decode MMIO register values.

Typical consuming flow is:

1. A GC/GFX 11 source file includes `gc_11_0_0_sh_mask.h` and the matching offset header.
2. Code reads or constructs a 32-bit register value, often using `REG_SET_FIELD`, direct shifts like `value << REGISTER__FIELD__SHIFT`, or direct masks like `REGISTER__FIELD_MASK`.
3. The packed value is written to an MMIO register, MQD image field, queue descriptor, clear-state table, or command processor state.
4. Later code or hardware interprets those bits as queue scheduling state, context save/restore state, GDS/GWS resource ownership, GUS QoS policy, DB render state, scissor/clip state, or color/depth target state.

Because the file only defines constants, wrong data here does not branch directly, but it changes the values written by control paths in GFX, MES, KFD, display, SDMA, SOC21, GFXHUB, and IMU code.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants define bit-level layout for hardware-facing 32-bit values.
- CP/HQD and MQD fields affect compute queue setup, queue full/empty behavior, read/write pointer policy, indirect buffer execution, EOP handling, context save/restore state, suspend state, AQL behavior, dequeue status, and privilege/kernel queue flags.
- GDS/GWS/OA fields affect per-VMID base/size/resource assignments, ordered-append allocation, global wave sync resource reset, and graphics/compute context-switch accounting.
- GUS fields affect GPU unit/system arbitration behavior: priority aging, urgency, queueing, credits, reserves, request controls, error reporting, and latency sampling.
- DB/PA/CB fields affect depth/stencil render behavior, depth bounds, HTILE/Z/stencil base registers, L2 cache policy bits, coherent destination bases, window/screen/generic/viewport scissor rectangles, clip rectangle rules, edge rules, and color target/write masks.
- Consumers rely on the matching `*_SHIFT` and `*_MASK` values being consistent. For example, `REG_SET_FIELD` clears `REGISTER__FIELD_MASK` and then inserts `field_val << REGISTER__FIELD__SHIFT`.

## Dependencies

- Direct include users of this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `mes_v11_0.c`, `imu_v11_0.c`, `sdma_v6_0.c`, `soc21.c`, `gfxhub_v3_0.c`, `amdgpu_amdkfd_gfx_v11.c`, `amdgpu_display.c`, `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`, and `kfd_device_queue_manager_v11.c`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; this chunk defines field positions and masks, not register addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h` is the nearby generated default-value companion for this ASIC generation.
- Generic consumers depend on token-pasting macros from `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- KFD MQD setup uses CP/HQD fields from this chunk directly, for example `CP_HQD_PQ_CONTROL__RPTR_BLOCK_SIZE__SHIFT`, `CP_HQD_PQ_CONTROL__UNORD_DISPATCH_MASK`, `CP_HQD_PQ_CONTROL__QUEUE_SIZE_MASK`, `CP_HQD_IB_CONTROL__MIN_IB_AVAIL_SIZE__SHIFT`, and privilege/kernel queue bits.
- MES queue setup uses `REG_SET_FIELD` with CP/HQD fields such as `CP_HQD_EOP_CONTROL`, `CP_MQD_CONTROL`, and `CP_HQD_PQ_CONTROL`.
- Graphics clear-state tables reference PA scissor register names and values adjacent to the scissor fields defined here, while actual offsets and packet programming are resolved outside this chunk.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed shift or mask can silently pack a field into the wrong bits while preserving successful compilation.
- Shift and mask pairs must agree. A mismatched pair causes `REG_SET_FIELD` to clear one bit range and write another, or causes `REG_GET_FIELD` to decode the wrong bits.
- Token-pasting consumers require exact register and field spelling. Renaming fields, changing instance numbers, or altering the `__FIELD__SHIFT` / `__FIELD_MASK` convention breaks callers even when the numeric value is unchanged.
- The first visible register is intentionally incomplete in this chunk: `CP_HQD_PQ_CONTROL` starts with masks at line 17386, while its comment, all shifts, `QUEUE_SIZE_MASK`, and `WPTR_CARRY_MASK` are in the previous chunk.
- The final visible register is also incomplete: `PA_SC_VPORT_SCISSOR_9_BR__BR_X__SHIFT` is visible at line 19881, but its remaining shift/mask lines continue after the requested range.
- Many repeated register families are generated patterns. VMID instances, GWS resources, watchpoint instances, L1 channel/SA counters, clip rectangles, and viewport scissors must preserve their numbering and field widths; off-by-one instance edits would compile but target the wrong hardware state.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on callers treating these as 32-bit register values. Signedness mistakes in local code can be subtle if values are widened before masking.
- Some masks represent multi-bit fields, not booleans. Callers must shift and bound field values before insertion; this header does not enforce valid ranges.
- This is a generated ASIC contract. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 17386 contain the start of `CP_HQD_PQ_CONTROL`, including the register comment, all shift values, and the first masks.
- Lines after 19881 contain the rest of `PA_SC_VPORT_SCISSOR_9_BR`, later viewport scissor instances, additional GC/GFX register fields, and the file's closing include guard.
- The actual MMIO addresses for all visible registers are in `gc_11_0_0_offset.h`, outside this chunk.
- Runtime behavior is in the consuming GFX, MES, KFD, display, SDMA, SOC21, GFXHUB, and IMU code paths; this chunk only supplies bitfield constants.
- Hardware-level meanings beyond field names, legal value ranges, reset values, and side effects require the generated defaults file, the offset file, driver programming sequences, or the external ASIC register specification.
