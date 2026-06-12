# Chunk Research: chunk_d998000c6160_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`  
Line range: 9658-12158

## Scope

This chunk is a generated AMD GC 9.1 register shift/mask header segment. It contains preprocessor constants only: `#define` macros for register bit-field shifts and masks, grouped by register comments and `addressBlock` comments. There are no functions, structs, enums, runtime branches, loops, data objects, or direct register reads/writes in this range.

The range starts in the middle of the GCEA IO priority area, with the visible tail of `GCEA_IO_RD_PRI_FIXED` and the complete `GCEA_IO_WR_PRI_FIXED` block. It then covers GCEA urgency/quantum/SDP/perf-counter fields, the complete visible `gc_tcdec` block, a large `gc_shdec` shader and compute register block, and the start of `gc_cppdec` command processor debug/error/UTCL1 fields. The range ends in the middle of `CPF_UTCL1_CNTL`; its final `FORCE_NO_EXE_MASK` field is outside this chunk.

This chunk contains 2,144 `#define` lines: 1,072 `__SHIFT` macros and 1,072 `_MASK` macros. The equal shift/mask count is local to this slice even though the first and last register groups are boundary-split across adjacent chunks.

## Exported API Surface

The exported API is the macro naming contract consumed by AMDGPU register programming code and generated helper tables:

- `<REGISTER>__<FIELD>__SHIFT` gives a bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for that field.

There are no callable entry points. Consumers combine these constants with companion register address macros, usually through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15 register access wrappers.

Visible macro families:

- `GCEA_IO_*` priority macros for fixed priority, urgency coefficients/modes, CID urgency masks, and read/write quantum priority tables.
- `GCEA_SDP_*` macros for SDP DRAM/final arbitration, DRAM/IO priority, tag and credit reserves, request controls, miscellaneous arbitration behavior, latency sampling, and perf counters.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, `TCC_*`, and `TCA_*` macros under `addressBlock: gc_tcdec`, covering texture cache and texture-channel control/status, cache policy tables, L2/TCC controls, EDC counters, error injection, invalidation, reset, and burst/arbitration controls.
- `SPI_SHADER_*` macros under `addressBlock: gc_shdec` for PS, VS, GS/ES, HS/LS, user data, program base addresses, resource descriptors, CU masks, wave limits, SGPR/VGPR allocation, LDS/scratch/trap/exception fields, and shader-user data payload registers.
- `COMPUTE_*` macros for compute dispatch dimensions, starts, thread counts, program addresses, dispatch packet/scratch addresses, program resource descriptors, VMID, CU/thread resource limits, restart/relaunch/wave restore, user data, and dispatch control bits.
- `CP_*` and `CPC_*` macros under `addressBlock: gc_cppdec` for command processor debug-fill controls/status/data, EOP queue wait timing, CPC MGCG sync timing, interrupt info/address/PASID, virtualization status, CP graphics error status, and CPG/CPC/CPF UTCL1 control fields.

## Register Block Inventory

Important line boundaries:

- Lines 9658-9886: tail of GCEA IO priority control, including read/write fixed priority, read/write urgency, 32-bit CID urgency masks, and three read plus three write quantum-priority registers.
- Lines 9887-10171: GCEA SDP arbitration, final arbitration, DRAM/IO priority tables, credit limits, tag/VCC/VCD reserve tables, request-control overrides, miscellaneous link/arbitration behavior, latency sampling selectors, and two perf-counter configuration/result-control blocks.
- Lines 10172-10915: `addressBlock: gc_tcdec`, starting with TCP invalidate/status/control and continuing through TCP channel steering/address/hash/credit/EDC fields, TC cache policy/volatile controls, TCI status/control, TCC control/error-injection/EDC/reset/writeback-invalidate controls, and TCA arbitration/burst/error-injection fields.
- Lines 10916-11674: `addressBlock: gc_shdec`, shader processor interface fields for graphics shader stages. This includes PS and VS program bases/resources plus 32 user-data registers each, GS/ES and HS/LS program/resource/address fields, and 32 common user-data registers.
- Lines 11675-11936: compute dispatch and program state: dispatch initiator, dimensions/start coordinates, thread counts, pipeline/perf enables, program and packet/scratch addresses, resource descriptors, VMID, resource limits, static CU masks for SE0-SE3, restart coordinates, trace/misc state, dispatch/threadgroup IDs, relaunch, wave restore address, 16 user-data registers, and `COMPUTE_NOWHERE`.
- Lines 11937-12158: `addressBlock: gc_cppdec`, command processor debug-fill and CPC/CP status/control fields through the visible part of `CPF_UTCL1_CNTL`.

## Control Flow

There is no executable control flow in the chunk. The only ordering is declarative:

1. A comment names a hardware register or address block.
2. Shift macros are emitted for the register fields.
3. Mask macros for the same fields follow.
4. Downstream code includes this header and performs runtime register access elsewhere.

The implied runtime flow is in consumers: build a register value by shifting a field value and masking it, then pass it to AMDGPU MMIO/register helpers. This header does not enforce value ranges, reset values, access permissions, write ordering, clear-on-read/write semantics, or polling requirements.

## State Represented

The chunk describes hardware-visible GPU state, not software-owned memory.

- GCEA arbitration state: DRAM/IO read/write priorities, urgency coefficients, urgency modes, CID masks, quantum priority values, SDP burst limits, read-only VC flags, error/halt behavior, read/write group priorities, tag limits, response/request credits, VC reserve allocations, request pass/chain overrides, early write return, link-manager thresholds, and latency/perf sampling controls.
- Texture/cache state: TCP invalidation and busy bits, cache hit/miss forcing, L1 size/hash/swizzle controls, channel steering, address topology, FIFO/request credits, EDC counters, TC L1/L2 load/store/atomic policies, volatile flags, TCI/TCC/TCA control bits, TCC writeback-invalidate completion, soft reset halt, burst masks, and unit-disable masks.
- Reliability/debug state in TC/TCC/TCA: EDC single/double error counters and many DSM/error-injection selector, delay, and single-write fields for cache RAMs, FIFOs, tag/data paths, return paths, dirty bits, and latency/control structures.
- Shader state: shader program low/high base addresses, per-stage resource words, VGPR/SGPR counts, priority, float mode, privilege, DX10 clamp, IEEE mode, FP16 overflow, scratch, trap, exception, LDS, stream-out, dispatch-draw, user SGPR count, CU enable, wave limit, SIMD disable, and 32-bit user-data payload registers for PS, VS, ES, LS, and common slots.
- Compute state: dispatch enable/modes, cache invalidation on dispatch, dimensions/start/restart coordinates, full/partial thread counts, program/packet/scratch addresses, compute resource descriptors, VMID, wave/threadgroup/CU resource limits, temporary ring sizing, static CU masks across shader engines, trace enable, relaunch/event/state payload, wave restore address, and 16 user-data payload registers.
- CP/CPC/CPF state: debug-fill policy/mtype/mode/enable, target address/data/command size, debug-fill status, EOP queue wait timing, MGCG sync cooldown/warmup, CPC interrupt metadata, virtualization status, CP graphics UTCL1 error reporting, and UTCL1 translation/cache control for CPG/CPC/CPF.

## Dependencies and Integration

This header segment depends on generated AMD GC 9.1 ASIC metadata. The macros are meaningful only with companion register address headers from the same ASIC family, plus AMDGPU code that knows the correct sequencing and access semantics.

Direct repository references found for visible tokens include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c` uses `COMPUTE_DISPATCH_INITIATOR` via `REG_SET_FIELD(..., COMPUTE_SHADER_EN, 1)` and lists `mmCP_GFX_ERROR` in debug/register-name data.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/polaris10_pwrvirus.h` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.c` reference `mmCP_DFY_CNTL`, tying the visible `CP_DFY_CNTL__*` field definitions to power-management/debug-fill programming paths.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_flat_memory.c` comments compare compute dispatch initiator fields across ASIC generations, showing that similarly named compute fields are part of KFD-visible hardware programming assumptions.
- Sibling ASIC headers define many same-named register fields for other generations, so generated token spelling and per-generation bit positions are part of a cross-family source-level ABI.

No include directives or conditional compilation are introduced in this range. The visible `addressBlock` labels are `gc_tcdec`, `gc_shdec`, and `gc_cppdec`; the preceding GCEA lines are a continuation of a GCEA block that began before this chunk.

## Risks and Edge Cases

- Incorrect shifts or masks silently misprogram hardware. There is no type checking at the macro site, and many fields are single-bit controls adjacent to unrelated high-impact fields.
- Boundary splitting matters. This chunk begins after the start of `GCEA_IO_RD_PRI_FIXED` and ends before completion of `CPF_UTCL1_CNTL`, so per-register validation requires adjacent chunks.
- Many registers expose control, status, counter, reset, invalidation, and error-injection semantics in the same generated style. A consumer cannot infer safe write behavior from the macro shape alone.
- Cache and memory-ordering fields are correctness-sensitive: TCP/TCC invalidate, volatile policy, UTCL1 bypass/drop/invalidate, force snoop, force dirty, and XNACK redo controls can affect coherency, VM fault behavior, and command processor progress.
- Shader and compute resource fields must match compiler/kernel metadata. Wrong VGPR/SGPR counts, LDS size, scratch enable, user SGPR count, exception/trap bits, or program addresses can hang waves or execute invalid code.
- Topology and scheduling fields such as CU masks, SIMD disable masks, wave limits, static thread management, and resource limits must agree with fused hardware and scheduler expectations.
- DSM/error-injection and debug-fill controls are hazardous outside diagnostics. Enabling injection, LFSR reset, debug-fill modes, or forced data paths can corrupt traffic or produce intentional errors.
- Several masks use high bits such as `0x80000000L`. Consumers should treat these as unsigned register masks; ad hoc signed arithmetic on `long` constants would be risky on non-LP64 assumptions.
- Similar names differ by path or stage, such as `GCEA_IO_RD_*` vs `GCEA_IO_WR_*`, `TC_CFG_L1_*` vs `TC_CFG_L2_*`, `SPI_SHADER_*_VS` vs `*_GS`/`*_HS`, and `CPG_UTCL1_CNTL` vs `CPC_UTCL1_CNTL` vs `CPF_UTCL1_CNTL`. Copy/paste mistakes can compile while targeting the wrong hardware block.

## Unresolved Cross-Chunk References

- Previous chunk: contains the earlier GCEA priority and likely GCEA address-block context, including the beginning of `GCEA_IO_RD_PRI_FIXED` before line 9658.
- Previous chunks: contain file header/include guard context and earlier GC 9.1 register families needed for whole-header ordering and generation provenance.
- Next chunk: completes `CPF_UTCL1_CNTL` by adding the remaining mask fields after `FORCE_SD_VMID_DIRTY_MASK`, including at least `MTYPE_NO_PTE_MODE_MASK` and `FORCE_NO_EXE_MASK`, then continues subsequent CP ring-buffer/register definitions.
- Companion `gc_9_1_offset.h` or equivalent register-address headers are outside this slice, so this report cannot map field macros to numeric MMIO addresses.
- Driver call sites are outside this chunk. Exact reset values, write-one-to-clear behavior, polling requirements, and safe sequencing for invalidation, reset, error, and interrupt fields must be resolved from consumers or hardware documentation.
