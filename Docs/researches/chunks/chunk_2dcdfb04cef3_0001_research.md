# Chunk Research: chunk_2dcdfb04cef3_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 1-2579

## Scope

This chunk is the first slice of the GC 11.5.0 shift/mask header. It contains the AMD license, the opening include guard, and generated-style preprocessor definitions for SDMA0 register fields.

The range defines no C functions, structs, enums, storage objects, or executable statements. Its exported API is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, plus the include-guard macro `_gc_11_5_0_SH_MASK_HEADER`.

Within the requested range there are 2,114 `#define` lines: 1,057 field shift macros, 1,056 field mask macros, and one include-guard define. The shift/mask count is intentionally imbalanced because the chunk ends at line 2579 after `SDMA0_F32_CNTL__HALT__SHIFT`; the matching masks and remaining `SDMA0_F32_CNTL` fields begin immediately after this chunk.

## APIs And Data Defined

The macro API covers two visible SDMA0 address blocks:

- `gc_sdma0_sdma0dec` starts at line 27 and dominates the chunk. It defines SDMA0 public decode fields for engine control, status, queue setup, memory-interface behavior, interrupts, timestamps, and diagnostics.
- `gc_sdma0_sdma0hypdec` starts at line 2540. The visible part defines ucode access, broadcast ucode access, VM context address fields, active function ID, virtual reset request, VM command control, and the first field of `SDMA0_F32_CNTL`.

Important register groups in `gc_sdma0_sdma0dec`:

- Top-level engine fields: `SDMA0_DEC_START`, `SDMA0_F32_MISC_CNTL`, `SDMA0_UCODE_VERSION`, global timestamp low/high, `SDMA0_POWER_CNTL`, `SDMA0_CNTL`, `SDMA0_CNTL1`, and `SDMA0_FREEZE`.
- Status and diagnostics: `SDMA0_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `SDMA0_FED_STATUS`, `SDMA0_AQL_STATUS`, `SDMA0_QUEUE_STATUS0`, `SDMA0_INT_STATUS`, error log, EDC counters/config/clear, ucode checksums, scratch RAM data/address, timestamp control, and public dummy registers.
- Memory and address behavior: `SDMA0_GB_ADDR_CONFIG`, readback version, physical address low/high, tiling/hash configuration, hole address low/high, HBM page config, base-address threshold, and global quantum.
- UTCL1 and virtual memory interfaces: `SDMA0_UTCL1_CNTL`, watermarks, timeout, page fields, read/write status, invalidation controls, read/write XNACK fields, TLBI/GCR control, and relax-ordering LUT fields.
- Atomic and copy-engine behavior: atomic control/pre-op fields, CE control, chicken bits, chicken bits 2, clock-gating status, CRD control, and RLC CGCG control.
- Queue reset/status fields: `SDMA0_QUEUE_RESET_REQ` provides reset request, ready, hang, and active bits for queues 0-7.

The chunk also defines eight repeated queue blocks, `SDMA0_QUEUE0_*` through `SDMA0_QUEUE7_*`. Each queue block has the same generated shape:

- Ring buffer control and pointer fields: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, read/write pointer low/high, read-pointer writeback address high/low, write-pointer polling address high/low, and AQL control.
- Indirect buffer fields: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`, and `PREEMPT`.
- Context and scheduling fields: `CONTEXT_STATUS`, `DOORBELL`, `DOORBELL_OFFSET`, `CSA_ADDR_LO/HI`, `SCHEDULE_CNTL`, `SKIP_CNTL`, `MINOR_PTR_UPDATE`, and `RB_PREEMPT`.
- Mid-command state: `MIDCMD_DATA0` through `MIDCMD_DATA10` and `MIDCMD_CNTL`.

`SDMA0_QUEUE*_DOORBELL_LOG` appears as a register comment for each queue, but no shift or mask macros are emitted for it in this chunk.

## Control Flow

There is no runtime control flow. The only preprocessor control flow is the file-level include guard opened at lines 23-24; its closing `#endif` is outside this chunk.

The generated ordering is data-table ordering rather than executable ordering:

1. License and include-guard prologue.
2. SDMA0 public decode field definitions.
3. Eight repeated queue field-definition groups.
4. Start of SDMA0 hypervisor decode field definitions.
5. Chunk boundary in the middle of the `SDMA0_F32_CNTL` field list.

Runtime control flow is in consumers that include this header and use the macros with AMDGPU register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO registers, allocate memory, mutate driver state, take locks, or perform I/O.

The constants indirectly affect hardware state when used by consumer code to compose or decode register values. In this range, incorrect constants could affect SDMA0 engine start/stop, power and clock gating, interrupt enables/status decoding, queue ring and IB programming, doorbell handling, VM context control, SR-IOV function reset state, UTCL1 invalidation/XNACK behavior, queue preemption, and diagnostics.

Many masks cover full 32-bit register values or aligned GPU-address fragments, for example `*_DATA_MASK`, `*_ADDR_MASK`, `*_OFFSET_MASK`, and queue base/pointer masks. Other masks are single-bit control/status flags or packed multi-bit fields. Consumers must pair each mask with its matching shift; the header does not enforce this pairing at compile time.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h` supplies the matching GC 11.5.0 register offset macros. This file supplies only field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes both `gc/gc_11_5_0_offset.h` and this shift/mask header, and uses AMDGPU field helpers to set and decode GCVM fields from the same ASIC generation.
- Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and SOC15 read/write helpers are external consumers of this naming convention. They depend on exact macro spellings like `<REG>__<FIELD>__SHIFT` and `<REG>__<FIELD>_MASK`.
- SDMA and VM management code elsewhere in AMDGPU is the likely consumer of the SDMA0-specific queue, control, interrupt, VM, and hypervisor fields visible here.
- Hardware register-database generation is an external source of truth. The local header shape indicates generated metadata, but this chunk alone cannot prove field semantics beyond the names, shifts, and masks.

## Risks And Invariants

- Boundary risk: the chunk ends inside `SDMA0_F32_CNTL`. Line 2579 defines only `SDMA0_F32_CNTL__HALT__SHIFT`; the remaining shifts and all masks for that register are in the next chunk.
- Header-integrity risk: the include guard opens in this chunk, but the closing `#endif` is far outside the range. This chunk is not a standalone compilable header slice.
- Pairing invariant: each field normally has both a `__SHIFT` and `_MASK` macro. The only visible imbalance is caused by the line-range boundary at `SDMA0_F32_CNTL`.
- Repetition risk: queue blocks 0-7 are nearly identical. Generation, copy, or review mistakes are easy to miss because names differ mainly by queue number.
- Empty-register-comment risk: `SDMA0_QUEUE*_DOORBELL_LOG` comments have no emitted field macros. Consumers cannot use field helpers for these comments unless definitions exist in another generated file or the register has no named fields.
- Reserved-field risk: several registers expose `RESERVED` masks. Driver code should avoid writing arbitrary values into reserved fields unless hardware documentation explicitly requires a preserved or fixed value.
- Address-alignment invariant: many low-address macros shift by 2 or 5 and mask off low bits. Consumers must pass aligned GPU addresses or offsets before applying these fields.
- Hardware risk: wrong values in SDMA queue base, pointer, doorbell, VM, preemption, or reset fields can corrupt DMA scheduling, hang queues, mis-handle VM faults, or write to unintended memory.
- Synchronization risk: this shift/mask header must stay synchronized with the matching offset header and any generated register tables for GC 11.5.0. Correct masks with wrong offsets, or correct offsets with wrong masks, are both hardware programming bugs.
- Macro namespace risk: these macros are global after inclusion. Including incompatible ASIC-family register headers in the same translation unit can produce redefinitions or accidental use of the wrong generation's fields.

## Unresolved Cross-Chunk References

- The rest of `SDMA0_F32_CNTL` is after line 2579, including thread checksum clear/reset/enable fields, priority fields, and all masks for the register.
- The remainder of `gc_sdma0_sdma0hypdec` continues after this range, followed by additional SDMA0 performance and later address blocks in the same oversized header.
- The file-level include guard close and any later GC 11.5.0 register field groups are outside this chunk.
- Matching register offsets are not in this file; they must be resolved through `gc_11_5_0_offset.h`.
- Runtime sequencing rules for programming SDMA queues, halting F32, resetting virtual functions, invalidating UTCL1/TLBI state, and handling preemption are not present in this macro-only slice.
- Bit access type semantics, reset values, write-one-to-clear behavior, and reserved-field requirements are not encoded here and require the hardware register reference or generated metadata outside this chunk.
