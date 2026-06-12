# Chunk Research: chunk_6abaa286ae51_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 10040-12497

## Scope

This chunk is a slice of a generated AMD GC 12.1.0 register field mask header. It contains only C preprocessor constants: 2,159 `#define` entries under 287 visible register-comment headings. The constants define bit shifts and masks for GPU hardware registers; there are no functions, structs, enums, conditional blocks, or executable statements in this range.

The requested range starts in the tail of `COMPUTE_RELAUNCH2`: the register comment and earlier fields are before line 10040, while this chunk includes `IS_STATE` and the visible masks. The range ends inside `CP_GFX_HQD_IQ_TIMER`: only the first five shift constants are visible through `CLOCK_COUNT`; the remaining fields and all masks continue after line 12497.

## APIs And Data Contract

The API surface is the macro namespace consumed by AMDGPU/KFD register-access helpers. Each register field normally appears as:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...L
```

Driver code can combine these with helper macros such as `REG_SET_FIELD()` or explicit shifts/masks when composing values for `RREG32_SOC15()`, `WREG32_SOC15()`, MQD setup, golden-register programming, interrupt enable/status handling, and debug/status dumps.

Major visible register groups:

- Compute tail registers at lines 10040-10080: `COMPUTE_RELAUNCH2`, `COMPUTE_RELAUNCH2_STATE_PAYLOAD`, `COMPUTE_DISPATCH_TUNNEL`, `COMPUTE_DISPATCH_END`, `COMPUTE_NOWHERE`, `SH_RESERVED_REG0/1`, and `COMPUTE_PREALLOC_CR_DB_BUFFER_SIZE`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_gccacdec` at lines 10083-10593: GC CAC/LCAC control, aggregate counters, EDC controls, throttle controls, EDC/PCC/PWRBRK/DIDT stall patterns, hysteresis/status/perf counters, CAC soft snapshot, CAC weights for CP/PMM/SDMA/CHC/RLC/GRBM/GLARB, XCD total aggregate counters, weighted-data scaling, and CAC indirect index/data.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gc_ea_cpwd_gceadec` at lines 10598-10939: GC EA CPWD virtual-channel mapping, SDP arbitration/priority/credits/reserves, request control, misc/status registers, backdoor command/data credit registers, invalid opcode reporting, poison/parity error injection and logging, and SDP enable.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_gcrdec` at lines 10946-10976: GCR PIO and NHTOE control/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cppdec` from line 10981 onward: CPC interrupt address/info/PASID, CP CU masks, CP virtualization, graphics error bits, CPG/CPC/CPF UTCL1 controls, ring-buffer and queue registers, CP interrupt controls/status, priority/VMID/doorbell ranges, FED status, fatal/F32 interrupts, CP power and ECC state, CP/CPF/CPC debug controls, ME1 pipe interrupt controls/status, context and suspend/resume controls, DDID/HPD controls, and the beginning of graphics HQD configuration.

## Control Flow

There is no local control flow. The only "flow" encoded here is hardware state layout: consumers set, clear, or test named bitfields in 32-bit register values.

Runtime use happens indirectly through files that include this header, including v12.1 AMDGPU/KFD code such as `gfx_v12_1.c`, `mes_v12_1.c`, `amdgpu_amdkfd_gfx_v12_1.c`, `kfd_mqd_manager_v12_1.c`, and `kfd_device_queue_manager_v12_1.c`. The common usage pattern is:

1. Select a register address from the matching GC 12.1.0 offset header.
2. Read an existing value or start from a default.
3. Use these `__SHIFT`/`_MASK` definitions, often through `REG_SET_FIELD()` or `REG_GET_FIELD()`, to update one field without corrupting adjacent fields.
4. Write the result to hardware, an MQD image, a golden-register table, or inspect it during status/error reporting.

The CP/HQD and doorbell macros near the end of this chunk are especially tied to queue setup and scheduling state. The CAC/EDC/throttle macros in the middle are tied to power/thermal/error-control programming and counters. The EA CPWD macros are tied to credit, virtual-channel, and error-injection/register programming for the graphics external-address path.

## State And Semantics

All visible state is compile-time symbolic metadata for memory-mapped registers. The header does not allocate runtime storage. Correctness depends on each mask matching the documented field width and each shift matching the least-significant bit of that mask.

Several semantic clusters are visible:

- Power/thermal accounting and throttling: `GC_CAC_*`, `GC_EDC_*`, `GC_THROTTLE_*`, `EDC_*`, `PCC_*`, `PWRBRK_*`, and `DIDT_*` fields configure counters, thresholds, stall patterns, hysteresis, throttle sources, and performance counters.
- Credit and routing state: `GC_EA_CPWD_*` fields configure VC selection, SDP arbitration, burst limits, tag limits, response credits, reserve pools, request chaining, link-manager behavior, and error handling.
- Command processor queue state: `CP_RB*`, `CP_GFX_HQD_*`, `CP_RB_DOORBELL_CONTROL`, `CP_GFX_MQD_BASE_ADDR*`, and related fields encode ring base addresses, read/write pointers, VMIDs, queue priority, quantum, buffer sizing, doorbells, dequeue requests, mapped/active state, and queue-manager options.
- Interrupt and error state: `CP_INT_*`, `CPC_INT_*`, `CP_ME1_PIPE*_INT_*`, `CP_GFX_ERROR`, `CP_FATAL_ERROR`, `CP_*_F32_INTERRUPT`, `*_FED_STATUS`, UTCL1 controls/errors, and ECC first-occurrence registers encode enable/status bits and error source classification.
- Debug and power gating controls: `CP_DEBUG`, `CP_CPF_DEBUG`, `CP_CPC_DEBUG`, `CP_PWR_CNTL`, `CP_CPC_MGCG_SYNC_CNTL`, and related fields expose low-level debug, clock-gating, halt, reset, and override bits.

Some registers are paired lower/upper or low/high values (`*_LO`, `*_HI`, `*_LOWER`, `*_UPPER`). Consumers must preserve the pairing and field widths when constructing 64-bit addresses/counters or split register state.

## Dependencies

Visible and inferred dependencies include:

- The matching GC 12.1.0 register offset/address header, which defines `reg...` names. This file only defines field layout, not register addresses.
- AMD register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15`.
- AMDGPU/KFD v12.1 components that include this header: graphics initialization, MES, KFD MQD/queue management, SDMA, GFXHUB, IMU, and SOC support.
- Hardware naming and register-generation inputs outside this chunk. The `addressBlock:` comments show this is generated from an ASIC register database, not handwritten API design.
- Neighboring chunks in this same header for complete register definitions that begin before or continue after the requested range.
- Other generated GC versions (`gc_12_0_0_sh_mask.h`, `gc_11_*_sh_mask.h`, etc.) may have similarly named fields with different shifts or masks; consumers must use the header for the active ASIC generation.

## Risks And Edge Cases

- The chunk is not syntactically or semantically standalone. It starts inside the `COMPUTE_RELAUNCH2` definition and ends inside `CP_GFX_HQD_IQ_TIMER`.
- A wrong mask or shift can silently program adjacent hardware fields. These errors are hard to detect at compile time because all definitions are plain preprocessor constants.
- Many register names are reused across AMD GPU generations with changed field placement or field availability. Copying values from another GC version is unsafe even when names match.
- Several fields control privileged, security, or stability-sensitive behavior: TMZ match/state, VMID/PASID, queue active/mapped/dequeue state, doorbell enable/offset, interrupt enables, error-halt/debug-disable bits, poison/parity injection, and clock/power gating overrides.
- Split address fields generally start at bit 2 for low address registers and use separate high registers. Consumers must preserve alignment and high/low composition.
- Interrupt-control and interrupt-status macros are similar but not interchangeable. Mixing enable bits with status bits can suppress interrupts or misread fault state.
- The `GC_CAC_IND_INDEX`/`GC_CAC_IND_DATA` pair exposes indirect access; incorrect ordering, locking, or index values in consumers can target the wrong indirect register.
- `CP_GFX_HQD_IQ_TIMER` is incomplete in this chunk. Any chunk-local analysis that expects both shifts and masks for that register will miss fields after line 12497.

## Unresolved Cross-Chunk References

- The beginning of `COMPUTE_RELAUNCH2` is before line 10040, so the full register heading and its `PAYLOAD`/`IS_EVENT` shift definitions are outside this chunk.
- The rest of `CP_GFX_HQD_IQ_TIMER` starts at line 12498 and includes additional shifts and all masks needed for a complete field definition.
- The CP/HQD block continues after this range, so later queue fields, HQ control/status, and other command-processor register definitions require subsequent chunk reports.
- Register address definitions are outside this `*_sh_mask.h` file and must be read from the corresponding GC 12.1.0 offset/header files.
- Runtime behavior depends on consumer code in AMDGPU/KFD v12.1 files. This chunk identifies the bitfield contract but does not show which fields each driver path actually programs.
- Hardware reset defaults and legal value ranges are not represented here except as mask widths; they must come from the generated register database, ASIC documentation, golden tables, or consuming driver code.
