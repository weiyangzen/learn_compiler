# Chunk Research: chunk_28a2a52d8781_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the opening slice of the generated AMD SDMA2 4.2.2 shift/mask header. It contains the AMD MIT-style license, opens the `_sdma2_4_2_2_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks in the `sdma2_sdma2dec` address block.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, or runtime initialization. It covers public SDMA2 registers, context-register access maps, power/clock/control/status fields, UTCL1/XNACK/page-fault fields, performance/error/IOV/ULV fields, the complete GFX and PAGE queue field sets, complete RLC0 through RLC4 queue field sets, and most of the RLC5 queue field set. The chunk ends at the comment marker `//SDMA2_RLC5_MIDCMD_CNTL`; the actual `SDMA2_RLC5_MIDCMD_CNTL__*` definitions start on the next source line outside this requested range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `SDMA2_<REGISTER>__<FIELD>__SHIFT` and `SDMA2_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants encode the low bit position for a field. `*_MASK` constants encode the field's 32-bit mask, usually with an `L` suffix.
- Lines 1-2570 contain 2,123 visible `#define` directives: 1 include-guard macro plus 1,061 shift macros and 1,061 mask macros.
- Simple full-register fields appear as `VALUE`, `DATA`, `OFFSET`, `ADDR`, `SIZE`, or `DUMMY` with full-width masks such as `0xFFFFFFFFL`; these still form part of the same generated bitfield API.
- Register access class maps are represented by packed bit maps such as `SDMA2_CONTEXT_REG_TYPE0..3` and `SDMA2_PUB_REG_TYPE0..3`, where each bit names a context/public register included in that type.

Major visible register families include:

- Microcode, VM, virtualization, and function identity: `SDMA2_UCODE_ADDR`, `SDMA2_UCODE_DATA`, `SDMA2_VM_CNTL`, `SDMA2_VM_CTX_LO/HI`, `SDMA2_VM_CTX_CNTL`, `SDMA2_ACTIVE_FCN_ID`, `SDMA2_VIRT_RESET_REQ`, and `SDMA2_VF_ENABLE`.
- Context/public register type maps: `SDMA2_CONTEXT_REG_TYPE0..3` and `SDMA2_PUB_REG_TYPE0..3`, which enumerate GFX context registers, public control/status registers, UTCL1 registers, error/perf registers, and IOV/ULV registers.
- Public SDMA controls and status: `SDMA2_MMHUB_CNTL`, `SDMA2_POWER_CNTL`, `SDMA2_CLK_CTRL`, `SDMA2_CNTL`, `SDMA2_CHICKEN_BITS`, `SDMA2_GB_ADDR_CONFIG`, read-pointer/IB fetch registers, `SDMA2_STATUS_REG`, `SDMA2_STATUS1_REG`, `SDMA2_STATUS2_REG`, and `SDMA2_STATUS3_REG`.
- Firmware/debug/error controls: `SDMA2_F32_CNTL`, `SDMA2_FREEZE`, phase quantum registers, EDC config/counter/clear fields, atomic controls and preop data, error log, dummy registers, F32 counter, and unbreakable control.
- UTCL1, page-fault, and XNACK handling: `SDMA2_UTCL1_CNTL`, `SDMA2_UTCL1_WATERMK`, read/write status fields, invalidation fields, read/write XNACK address/vector fields, timeout limits, and page request attributes.
- Ordering, physical address, performance, and isolation: `SDMA2_RELAX_ORDERING_LUT`, `SDMA2_PHYSICAL_ADDR_LO/HI`, `SDMA2_PERFMON_CNTL`, perfcounter result/range fields, credit control, `SDMA2_GPU_IOV_VIOLATION_LOG`, `SDMA2_ULV_CNTL`, EA DBIT address data/index, and `SDMA2_GPU_IOV_VIOLATION_LOG2`.
- Queue context families: the GFX and PAGE queues plus RLC0 through RLC5 define repeated fields for ring-buffer control/base/read/write pointers, write-pointer polling, IB control/base/size/offset, skip/context status, doorbell/log/offset, watermarks, CSA addresses, preemption, dummy registers, AQL control, minor pointer updates, and mid-command data words.
- The RLC blocks are regular instance copies. Within this chunk, RLC0 through RLC4 include their `MIDCMD_CNTL` shift/mask definitions, while RLC5 only reaches `MIDCMD_DATA8` before the chunk boundary comment for `MIDCMD_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by driver code through compile-time macro expansion.

The typical consuming flow is:

1. An SDMA implementation includes `sdma2_4_2_2_offset.h` for register offsets and this file for field shifts/masks.
2. Register access code builds an MMIO address from the matching offset macro, often through `SOC15_REG_OFFSET(...)`, per-engine base arithmetic, or direct offset tables.
3. Field helper macros such as `REG_SET_FIELD` or `REG_GET_FIELD` paste the register and field names into `SDMA2_<REGISTER>__<FIELD>_MASK` and `SDMA2_<REGISTER>__<FIELD>__SHIFT`.
4. The resulting value is written to or read from SDMA hardware with `RREG32`/`WREG32` style helpers.

This chunk therefore affects runtime behavior indirectly. Incorrect masks or shifts can cause consumers to set the wrong SDMA control bits, misinterpret status bits, program ring-buffer/IB/doorbell state incorrectly, or lose error/IOV/XNACK diagnostics while still compiling successfully.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes itself.
- Its constants define how consumers pack and unpack SDMA2 MMIO register fields.
- Hardware state reached through consumers includes SDMA microcode access, VM and virtualization state, clock/power state, trap and interrupt enables, ring buffers, indirect buffers, write-pointer polling, doorbells, preemption, AQL mode, UTCL1 translation and XNACK state, EDC counters, performance counters, GPU IOV violation logging, and ULV interrupt/status state.
- Queue field definitions are highly replicated across GFX, PAGE, and RLC queue families. Their identical bit layouts allow consumers to reuse queue programming logic across queue instances, but only if prefix and offset selection are paired correctly.
- Context/public register type bitmaps represent hardware-visible save/restore or access classifications; changing those bit assignments would affect which SDMA registers are treated as part of each register group.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes this header with `sdma2_4_2_2_offset.h` and the other SDMA engine headers. It uses SDMA register offsets and field helpers for golden settings, engine setup, ring/IB enablement, power/clock control, trap setup, and EDC configuration.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c` includes this header with the matching SDMA2 offset header for Arcturus KFD SDMA queue handling. It computes per-engine/per-RLC register offsets and programs queue MQD state.
- The companion offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_offset.h`, which supplies `mmSDMA2_*` offsets and `*_BASE_IDX` values. This chunk supplies field layout only.
- Macro consumers depend on AMD register helpers from the amdgpu/SOC15 infrastructure, including patterns such as `SOC15_REG_OFFSET`, `SOC15_REG_GOLDEN_VALUE`, `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, and `WREG32`.
- Neighbor generated headers for `sdma0`, `sdma1`, and `sdma3` through `sdma7` provide parallel engine-specific names. Cross-engine code often assumes comparable layouts while selecting an engine-specific prefix or base offset.
- Broader comparison points include combined GC/SDMA register headers such as `gc_10_3_0_sh_mask.h` and `sdma_4_4_0_sh_mask.h`, which contain similarly named SDMA2 field definitions for other ASIC register packaging.

## Risks And Invariants

- Numeric fidelity is the central invariant. A single wrong shift or mask can preserve compilation while causing writes to affect the wrong hardware bits.
- Shift/mask pairing must remain exact. Each field needs both `__SHIFT` and `_MASK` definitions with matching names; validators must account for the line-range cutoff before reporting the final `SDMA2_RLC5_MIDCMD_CNTL` comment as an incomplete local definition.
- Prefixes are semantic. `SDMA2_GFX_*`, `SDMA2_PAGE_*`, and `SDMA2_RLCn_*` may share identical field layouts, but token-pasting consumers require the exact generated register prefix.
- The RLC queue blocks are instance-regular. Copying a field layout across the wrong instance name or mismatching it with the wrong offset macro can target the wrong KFD/SDMA queue.
- Reserved fields are visible as masks in some registers. They should not be treated as safe writable controls without the hardware programming guide or generated defaults.
- Several fields describe status, fault, IOV, EDC, or interrupt-clear behavior. Read/modify/write code must know whether a bit is read-only, write-one-to-clear, sticky, or latched; this header does not encode access type.
- Full-width masks such as `0xFFFFFFFFL` are intentional for data/address/pointer registers. Static analysis should not flag them as overly broad without checking the register semantics.
- This generated header opens its include guard in this chunk and closes later in the file, so lines 1-2570 are not a standalone compilable header.
- Manual edits are high risk. These macros are generated hardware ABI data and should normally be regenerated from the authoritative register database rather than hand-adjusted.

## Unresolved Cross-Chunk References

- The `SDMA2_RLC5_MIDCMD_CNTL` register starts at the final line as a comment only. Its `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask definitions begin after line 2570 and are outside this chunk.
- The remainder of `sdma2_4_2_2_sh_mask.h` after line 2570 contains the rest of RLC5, RLC6/RLC7 queue field definitions, additional trailing generated content, and the closing `#endif`.
- Offset values, base indexes, and absolute MMIO addresses require `sdma2_4_2_2_offset.h` plus SOC15 base-address data; they cannot be resolved from this shift/mask chunk alone.
- Runtime access rules for fields such as reserved bits, status bits, fault logs, clear bits, and doorbell capture bits require hardware documentation or consuming driver code beyond this chunk.
- The source generator or ASIC register database that explains repeated layouts, gaps, reserved masks, and per-register access attributes is not visible here.
