# Chunk Research: chunk_bcd4d2769d4f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 12154-14611

## Scope

This chunk is a generated AMD GC 9.2.1 register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, runtime branches, or executable statements. The visible API is 1,357 `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros used by AMDGPU code to pack, update, and decode fields in graphics-core MMIO registers whose offsets are defined elsewhere.

The range begins in the middle of the `CP_RB_VMID` field set, continues through command processor ring, interrupt, scheduler, SPI, HQD/MQD, DIDT/CAC, and TCP field definitions, and ends after the first `TCP_GATCL1_DSM_CNTL` shift macro. Several address-block transitions are fully visible inside the chunk: `gc_cppdec2`, `gc_spipdec`, `gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, and `gc_tcpdec`.

## APIs And Register Families

The exported API is the macro namespace in this header. Each macro follows the generated pattern `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`; consumers combine these with register offset macros and read/write helpers to form bitfield values.

The initial CP ring segment covers ME0 ring VMID selection, ring write pointers, doorbell controls and ranges, UTCL1 error halt flags, ring base/control/read-pointer addresses for rings 1 and 2, ring active bits, and per-ring interrupt enables/status bits for rings 0 through 2. Repeated interrupt fields include VM doorbell write, ECC, GPF, WRM poll timeout, compare/context busy, context empty, graphics idle, privileged instruction/register, opcode error, timestamp, reserved-bit error, and generic interrupt bits. `CP_INT_STATUS_RING0` uses the field spelling `GCNTX_BUSY_INT_STAT`, while the related enable and ring 1/2 status macros use `CNTX_*` spelling.

The following CP and CPC block defines power and memory sleep controls, ECC first-occurrence location fields, packet-queue write-pointer polling, ME1/ME2 pipe interrupt controls and statuses for four pipes each, pipe priority counters and priority selectors, program-counter and interrupt-routine start fields, context limits, IQ wait timing, RB base-high fields, VMID reset/preempt/status fields, CPC interrupt control/status/context-id, PQ doorbell status, CPC instruction-cache base/control/op fields, and MEC F32 interrupt-disable masks.

The `gc_cppdec2` block defines scheduler-facing CP fields: eight `CP_RB_DOORBELL_CONTROL_SCH_*` register layouts with doorbell offset, enable, and hit fields; `CP_RB_DOORBELL_CLEAR`; GFX MQD base/control fields; ring status; CPG/CPC/CPF UTCL1 fault/status fields; shader-dispatch control; soft-reset control; and CPC GFX control.

The `gc_spipdec` block defines shader processor input arbitration and debug fields. It includes SPI arbitration priorities and cycles, command-debug system selectors for GFX/HP3D/CS pipes, wave-control pipe percentage fields for graphics, HP3D, and compute queues, global debug wave/trap controls and trap data, compute queue reset, CU resource reservation masks and enable fields for CU groups 0 through 15, compute wavefront context save, and arbitration control.

The `gc_cpphqddec` block defines hardware queue descriptor and MQD fields. It includes HQD GFX control/status, HPD ROQ offsets/status/UTCL1 error fields, MQD base address, HQD active/VMID/persistent state, pipe and queue priority, quantum controls, PQ base/read/write pointer/report/poll/doorbell/control fields, IB base/read pointer/control, IQ timer/read pointer, dequeue and offload controls, semaphore/message/atomic preop fields, HQ scheduler/status/control registers, MQD control, EOP base/control/read/write pointers/events, context-save base/control/size/stack/workgroup-state/GDS fields, HQD error bits, EOP write-pointer memory, AQL control, and PQ write-pointer low/high fields.

The `gc_didtdec` and `gc_gccacdec` blocks define indirect-index/data and power/throttling controls. They include DIDT and CAC auto-increment index bits, CAC aggregate bounds, PCC performance counter, soft control, DIDT min/max/delta and per-block weights, EDC enable/reset/stall/throttle pattern controls, EDC threshold, DIDT/EDC droop controls, global throttle controls, and GC/SE CAC indirect index/data fields.

The visible `gc_tcpdec` portion defines four TCP watchpoint triplets (`TCP_WATCH0..3_ADDR_H`, `ADDR_L`, and `CNTL`), with address-high/address-low fields and control fields for mask, VMID, ATC, mode, and valid. It also defines `TCP_GATCL1_CNTL` invalidation, force-miss, force-in-order, FIFO-depth, and cache-size reduction fields. The chunk ends after the first `TCP_GATCL1_DSM_CNTL` shift macro, leaving the rest of that register in the next chunk.

## Control Flow

There is no runtime control flow. The effective generated-file flow is declarative:

1. Register comment markers name a register.
2. One or more `__SHIFT` macros define bit positions.
3. Corresponding `_MASK` macros define the occupied bits.
4. Address-block comments partition register families by hardware decode block.
5. Patterned instance groups repeat the same field layout across rings, pipes, schedulers, compute units, watchpoints, and queues.

The sequence itself matters for research and generated-database auditing, but C consumers do not execute it. Include order matters only insofar as these macros must be visible before use and must not conflict with another generated header.

## State

This chunk has no mutable runtime state. Its compile-time state is the set of preprocessor symbols it defines. Hardware state encoded by these symbols includes ring write pointers and active bits, doorbell offsets/enables/hit state, interrupt enable/status bits, VMID reset/preempt state, queue descriptor and MQD fields, SPI debug/trap/resource-reservation fields, power/throttle/droop controls, and TCP watchpoint/cache-control fields.

Most fields are 32-bit register slices. Some registers expose full-width fields, such as ring write pointers, base addresses, trap data, indirect data, and thresholds. Others encode narrow flags or packed small fields, such as 4-bit VMIDs, 2-bit priority selectors, 16-bit high-address portions, aligned doorbell offsets shifted by two bits, and TCP address-low fields shifted by six bits.

## Dependencies

This chunk depends on the rest of the generated ASIC register set:

- Earlier lines provide the header guard, file metadata, address-block context before this range, and the start of the `CP_RB_VMID` macro group.
- Neighboring `gc_9_2_1_offset.h` or equivalent generated offset headers are required to know the numeric MMIO addresses for these named registers.
- AMDGPU register helper macros are expected to combine `__SHIFT` and `_MASK` values when setting or extracting fields; this header only provides raw constants.
- Correct semantics depend on the GC 9.2.1 register database that generated this header, including side effects, access permissions, reset values, and whether a status bit is write-one-to-clear.
- Users of CP, SPI, HQD, DIDT/CAC, and TCP fields must also coordinate with firmware, scheduler, VM, interrupt, and power-management code outside this chunk.

## Risks And Edge Cases

- The chunk starts with `CP_RB_VMID` masks but not the matching `CP_RB_VMID__RB*_VMID__SHIFT` lines, which are immediately before the requested range. A standalone report must treat `CP_RB_VMID` as a boundary-spanning register.
- The chunk ends at `TCP_GATCL1_DSM_CNTL__SEL_DSM_TCP_GATCL1_IRRITATOR_DATA_A0__SHIFT`; the remaining shifts and masks for that register are outside the range. Any generated consistency check must merge with the next chunk before validating that register.
- Repeated CP interrupt blocks are similar but not byte-for-byte semantically identical. In particular, `CP_INT_STATUS_RING0` names bit 0x13 as `GCNTX_BUSY_INT_STAT`, while ring 1/2 status and the interrupt-enable registers use `CNTX_*` naming.
- Several fields are aligned address or doorbell fields with low bits omitted by the mask and nonzero shifts. Writing raw byte addresses without applying the generated shift/mask convention can silently drop low bits or target the wrong aperture.
- Doorbell, preemption, reset, interrupt, cache invalidation, and throttle fields can have hardware side effects. The header does not identify which fields are read-only, sticky, write-one-to-clear, self-clearing, or firmware-owned.
- Patterned instance groups such as scheduler doorbells 0-7, ME1/ME2 pipe interrupts, CU reservation registers, HQD queues, and TCP watchpoints invite arithmetic assumptions. The masks show field layouts, not proof that all instances are interchangeable in every device configuration.
- Full-width masks ending in `L` are C integer constants whose exact signedness can vary with platform type widths; normal Linux builds handle this through unsigned register operations, but ad hoc tooling should parse them as 32-bit values.

## Unresolved Cross-Chunk References

- The file-level include guard, generation banner, and earlier CP register families are outside this chunk.
- `CP_RB_VMID` is split across the previous chunk and this chunk.
- `TCP_GATCL1_DSM_CNTL` is split across this chunk and the next chunk, followed by later TCP control and UTCL1 fields.
- Register offset definitions and base-index metadata for these register names are in separate generated headers and are not visible here.
- Runtime call sites that consume these macros, including AMDGPU CP queue setup, interrupt handling, compute scheduling, debug/trap handling, power/throttle programming, and TCP watchpoint/cache code, are outside this chunk.
- Field reset values, access modes, firmware ownership rules, and hardware side effects cannot be determined from this shift/mask-only segment.
