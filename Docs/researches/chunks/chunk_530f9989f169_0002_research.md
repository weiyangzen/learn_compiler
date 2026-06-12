# Chunk Research: chunk_530f9989f169_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 2609-5212

## Scope

This chunk is a generated AMD SDMA 4.4.0 register bitfield header segment. It contains only preprocessor constants: 2,120 `#define` entries in the requested range, split into 1,062 `__SHIFT` constants and 1,058 `_MASK` constants. There are no functions, structs, enums, executable statements, initialization routines, or direct control-flow constructs.

The range starts inside the `SDMA0_RLC6` run-list context register family, beginning at `SDMA0_RLC6_MIDCMD_DATA4`. It then covers the full `SDMA0_RLC7` context family, crosses the `// addressBlock: sdma0_sdma1dec` marker, covers broad SDMA1 engine-level register fields, and continues through `SDMA1_GFX`, `SDMA1_PAGE`, and `SDMA1_RLC0` through most of `SDMA1_RLC5`. The range ends in the middle of `SDMA1_RLC5_MIDCMD_CNTL`: only its shift constants are visible here, while the masks continue after line 5212.

## APIs And Exported Surface

The exported API is a macro namespace consumed by AMDGPU code that needs to pack, extract, compare, or update SDMA register fields. Each field generally appears as:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask in register-width form.

The visible context/register-channel families include:

- Tail of `SDMA0_RLC6`: `MIDCMD_DATA4` through `MIDCMD_DATA10` and `MIDCMD_CNTL`.
- Complete `SDMA0_RLC7` ring/context controls: ring-buffer base/read/write pointers, write-pointer polling, read-pointer writeback, indirect buffer controls, skip count, context status, doorbell/status/log, watermark, doorbell offset, CSA address, preemption, dummy register, AQL control, minor pointer update, and mid-command save/restore data.
- Complete `SDMA1_GFX` and `SDMA1_PAGE` queue families, with the same ring-buffer, IB, doorbell, status, CSA, preempt, AQL, and mid-command macro pattern.
- Complete `SDMA1_RLC0` through `SDMA1_RLC4`, and most of `SDMA1_RLC5`, using the same RLC queue macro pattern.

The SDMA1 engine-level field families in this chunk cover:

- Basic firmware and public control fields: `UCODE_ADDR`, `UCODE_DATA`, `VF_ENABLE`, `CONTEXT_GROUP_BOUNDARY`, `POWER_CNTL`, `CLK_CTRL`, `CNTL`, `PROGRAM`, `ID`, and `VERSION`.
- Status and diagnostics: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `CLK_STATUS`, `ERROR_LOG`, scratch RAM address/data, public dummy registers, and RAS status.
- Memory, addressing, and translation controls: `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `HBM_PAGE_CONFIG`, physical address registers, UTCL1 control, watermarks, read/write status, invalidation, XNACK, timeout, and page registers.
- Reliability and error reporting: `CC_SDMA1_EDC_CONFIG`, `EDC_COUNTER`, `EDC_COUNTER2`, RAS status fields, and ECC/parity-style counters/status bits.
- Scheduling/performance controls: phase quantum registers, `BA_THRESHOLD`, `RD_BURST_CNTL`, `F32_CNTL`, `FREEZE`, atomic controls/preop values, relax-ordering LUT, performance counter config/result/control registers, credit control, ULV control, CE control, and F32 counter.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows the generated hardware register map:

1. Completion of the `SDMA0_RLC6` mid-command field group that started in the previous chunk.
2. A full `SDMA0_RLC7` queue/context register block.
3. Transition to SDMA1 register decoding at `// addressBlock: sdma0_sdma1dec`.
4. SDMA1 engine-global configuration, status, power, clock, memory-translation, error, performance, and diagnostic fields.
5. SDMA1 queue/context blocks in order: `GFX`, `PAGE`, `RLC0`, `RLC1`, `RLC2`, `RLC3`, `RLC4`, and partial `RLC5`.

Runtime behavior is supplied by external AMDGPU driver code that includes this header and combines these masks/shifts with register address macros and MMIO/configuration-space access helpers.

## State And Data Model

This chunk models hardware register state indirectly. It does not allocate or mutate software state. The constants describe bit layouts for SDMA hardware and queue/context state.

Important state domains represented here include:

- Ring-buffer state: enable, size, privilege, VMID, base address, read pointer, write pointer, write-pointer polling controls, read-pointer writeback addresses, and polling addresses.
- Indirect-buffer state: enable, swap mode, command VMID, IB read pointer, offset, base address, size, sub-remaining size, and whether context switches can happen inside IB processing.
- Queue/context execution state: selected, idle, expired, exception code, context-switch ability/readiness, preempted state, preempt-disable state, skip count, and explicit preempt request bits.
- Doorbell and notification state: doorbell enable/capture, doorbell log back-end error/data, doorbell offset, write-pointer update pending/fail counts, and write-pointer poll timing.
- Mid-command/context-save state: `MIDCMD_DATA0` through `MIDCMD_DATA10` full-width payload fields plus `MIDCMD_CNTL` flags for data validity, copy mode, split state, and preemption allowance.
- Engine-level SDMA1 state: firmware microcode access, power/clock gating controls, engine status bits, address-translation/TLB state, XNACK status, error counters, RAS logging, performance counters, atomic preop values, physical address scratch fields, and memory ordering behavior.

Most data payload and pointer fields are full-width or address-aligned masks. Address-low fields commonly reserve low bits via masks such as `0xFFFFFFFC` or `0xFFFFFFE0`, so consumers must preserve alignment semantics when composing register values. Masks use `L` integer suffixes and should be applied with types wide enough for the target 32-bit register value.

## Dependencies

This chunk depends on the broader generated SDMA register header set:

- The include guard, copyright, and initial `sdma0_sdma0dec` context are outside this range.
- Register address/offset macros are not defined here; they are provided by sibling generated headers such as `sdma_4_4_0_offset.h`.
- Consumers are AMDGPU SDMA code paths that include ASIC register headers and use common register access helpers, for example golden-register setup and queue/ring programming code elsewhere under `drivers/gpu/drm/amd`.
- Hardware semantics for read-only status, write-sensitive controls, write-one-to-clear bits, firmware-owned fields, and reset behavior come from AMD SDMA specifications or driver usage patterns, not from this mask header alone.

There are no local includes, function calls, type references, or macro invocations inside the chunk.

## Risks And Review Notes

- Because this is generated hardware metadata, hand edits are high risk. A one-bit shift or mask error can corrupt ring setup, IB processing, doorbell routing, context switching, preemption, virtual-memory association, error reporting, or power/clock behavior.
- The repeated `GFX`, `PAGE`, and `RLCn` queue blocks are mechanically patterned. They are easy to audit by comparing families, but also vulnerable to generator drift where one context gets a mismatched field, mask, or alignment constraint.
- The chunk crosses from SDMA0 to SDMA1. Prefix accuracy is essential: `SDMA0_RLC7_*` and `SDMA1_RLC*_*` names have similar fields but map to different hardware instances.
- Operationally sensitive fields include `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, `IB_ENABLE`, `CMD_VMID`, `DOORBELL__ENABLE`, `PREEMPT__IB_PREEMPT`, power/clock control bits, UTCL1 invalidation/XNACK fields, RAS status, and performance counter controls.
- Address and pointer macros expose alignment through masks rather than explicit helper functions. Callers that shift or mask in the wrong order can silently drop low bits or program invalid addresses.
- This header only defines masks and shifts. It does not indicate access permissions, reset values, locking requirements, ordering/barrier needs, or whether firmware owns a field at a given time.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of the `SDMA0_RLC6` queue/context family, including `MIDCMD_DATA0` through `MIDCMD_DATA3` and the earlier ring/IB/status/doorbell definitions for that context.
- Next chunk: completes `SDMA1_RLC5_MIDCMD_CNTL` masks and then continues with `SDMA1_RLC6` and later SDMA1 context/register families.
- Sibling generated headers: register offsets and base-index macros for these field definitions are outside this file segment, especially in `sdma_4_4_0_offset.h`.
- External AMDGPU code: actual read/write paths must be inspected elsewhere to determine which macros are used for queue initialization, golden-register programming, debug/status reads, RAS handling, or firmware coordination.
