# Chunk Research: chunk_ee550ac39129_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`  
Line range: 2471-4975

## Scope Notes

This chunk is a generated AMD GPU register-offset header segment for the GC 10.1.0 register map. It contains C preprocessor constants only: each visible register name is exposed as an `mm...` macro with a hexadecimal register offset, usually followed by a companion `..._BASE_IDX` macro whose value is `0`. There are no functions, types, runtime branches, or executable statements in this range.

The range starts inside the `gc_sqdec` address block that began before this chunk and ends inside the `gc_cppdec` address block. Within the requested lines there are 1,215 register-offset macros and 1,214 complete `BASE_IDX` companion macros; the mismatch is because line 4975 contains `mmCPC_DDID_BASE_ADDR_LO` and its companion appears immediately after this chunk.

## APIs and Responsibilities

The public API surface of this chunk is the set of preprocessor names consumed by AMDGPU driver code to address hardware registers. The macros are part of the include-layer contract used by register access helpers, packet-building code, initialization tables, debug paths, and power/error-management code elsewhere in the driver.

Major visible register families include:

- `SQ`/`SQC`/`SQG`: shader queue and shader cache constants, including shader trap/TMA/TBA high/low pieces, watchpoint registers, thread-trace buffer/status/counters, indirect SQ access, time registers, loop-buffer counters, EDC controls, and SQC UTCL0 cache controls.
- `SPI`/`SX`: shader processor interpolator and shader export/control registers, including wave limits, wave lifetime limits/status arrays, LDS/shared settings, shader program resources, shader user data windows, request controls, and priority/user accumulators for graphics shader stages.
- `TD`, `TA`, `TCP`, `TCI`: texture/data/cache-related register constants such as power/control, status, invalidation, EDC, and scratch registers.
- `GDS`: global data share configuration, VMID/partition sizing, address/watch controls, OAC controls, and work-distributor CSB register constants.
- `DB`, `CB`, `GB`, `CC`, `GC`: depth/color buffer and global graphics configuration constants, including redundancy controls, address config, tiling/stencil/depth performance controls, cache eviction points, and EDC/user config registers.
- `GCEA`: graphics client/event access blocks and SDP/UTCL1/L2 reserve, control, status, mode, timeout, and arbiter constants across three visible GCEA blocks.
- `RMI`, `PMM`, `GCR`, `UTCL1`, `GCATCL2`: register memory interface, performance/power monitor, graphics cache request, UTCL1, and ATC/L2 error/client control constants.
- `GCVM`, `GCMC`, `GCVML2`: graphics VM L2, page fault, virtual context, shared PF/VC, context page table, TLB, protection, and fault/status constants.
- `COMPUTE`: compute dispatch, static thread management, resource, scratch, trap, queue, wave restore/save, restart, dispatch ID, and compute user-data/accumulator constants.
- `CP`/`CPC`/`CPG`/`CPF`: command processor, command processor control, graphics pipe, and fetcher constants for rings, queue status, interrupt controls/status, priorities, program-counter starts, VMID reset/preempt/status, suspend context save, and DDID base address low at the chunk boundary.

Visible address-block metadata:

- Continuation of `gc_sqdec` from earlier lines: lines 2471-2573, offsets `0x10bd`-`0x1179`.
- `gc_shsdec`, base `0x9000`: lines 2579-2725, offsets `0x11b8`-`0x1295`.
- `gc_tpdec`, base `0x9400`: lines 2731-2753, offsets `0x12c5`-`0x1304`.
- `gc_gdsdec`, base `0x9700`: lines 2759-2783, offsets `0x1360`-`0x136e`.
- `gc_rbdec`, base `0x9800`: lines 2789-2983, offsets `0x13ac`-`0x147f`.
- `gc_gceadec2`, base `0x9c00`: lines 2989-3033, offsets `0x14a0`-`0x14bf`.
- `gc_spipdec2`, base `0x9c80`: lines 3039-3043, offsets `0x14c0`-`0x14c2`.
- `gc_gceadec3`, base `0x9dc0`: lines 3049-3069, offsets `0x1510`-`0x151a`.
- `gc_rmi_rmidec`, base `0x9e00`: lines 3075-3133, offsets `0x1520`-`0x1543`.
- `gc_pmmdec`, base `0x9f80`: lines 3139-3151, offsets `0x1580`-`0x1586`.
- `gc_utcl1dec`, base `0x9fa0`: lines 3157-3163, offsets `0x1588`-`0x158b`.
- `gc_gcatcl2dec`, base `0xa000`: lines 3169-3191, offsets `0x15a0`-`0x15ad`.
- `gc_gcvml2pfdec`, base `0xa100`: lines 3197-3265, offsets `0x15e0`-`0x1606`.
- `gc_gcvml2vcdec`, base `0xa200`: lines 3271-3675, offsets `0x1620`-`0x16ea`.
- `gc_gcvmsharedpfdec`, base `0xa590`: lines 3681-3719, offsets `0x1704`-`0x1717`.
- `gc_gcvmsharedvcdec`, base `0xa600`: lines 3725-3739, offsets `0x1720`-`0x1727`.
- `gc_gceadec`, base `0xa800`: lines 3745-4001, offsets `0x17a0`-`0x189f`.
- `gc_tcdec`, base `0xac00`: lines 4007-4023, offsets `0x18a0`-`0x1903`.
- `gc_shdec`, base `0xb000`: lines 4029-4679, offsets `0x19a1`-`0x1c1f`.
- `gc_cppdec`, base `0xc080`: lines 4685-4975, offsets `0x1dd5`-`0x1e6b`, continuing past this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows the generated register map:

- Address-block comments introduce contiguous groups of related register constants.
- Each register constant is normally emitted as a pair: `#define mmNAME 0x...` followed by `#define mmNAME_BASE_IDX 0`.
- Groups often contain numbered arrays or stage-specific windows, such as `mmSPI_WF_LIFETIME_LIMIT_0` through `_9`, `mmSPI_WF_LIFETIME_STATUS_0` through `_31`, `mmSPI_SHADER_USER_DATA_<stage>_<n>`, `mmGCVM_CONTEXT<n>_*`, and `mmCOMPUTE_USER_DATA_<n>`.
- Some groups deliberately provide alias names for the same offset. The generated header preserves both semantic names so different driver call sites can use the spelling that matches their hardware block or legacy naming.

Preprocessor include order is the only meaningful "flow": code including this header receives these names before compiling register operations. Consumers combine these offsets with base/index information through AMDGPU register-access macros defined elsewhere.

## State and Data Structures

This chunk does not define mutable C state. Its state is compile-time symbolic state:

- Register-offset macros map symbolic `mm...` names to DWORD-style register offsets such as `0x10bd`, `0x19ac`, or `0x1e6b`.
- Companion `..._BASE_IDX` macros are all `0` in this range and identify the base-index slot expected by the wider ASIC register-access machinery.
- Address-block comments provide generator metadata: logical block name and block base address. The comments are not C API themselves, but they are useful for maintenance, regenerated diff review, and cross-checking against hardware XML/register specifications.
- Repeated macro patterns encode structured hardware register arrays without C arrays, for example VM context page-table low/high pairs, shader-stage user data registers, CP ring priority/register aliases, and per-ME/per-pipe interrupt controls.

Notable duplicate offset aliases visible in this chunk include:

- `mmSQ_WREXEC_EXEC_HI` and `mmSQ_WREXEC_EXEC_LO` both map to `0x1151`.
- `mmSPI_SHADER_PREF_PRI_ACCUM_*` and `mmSPI_SHADER_USER_ACCUM_*` aliases for PS, VS, ESGS, and LSHS map to the same offsets within each stage.
- `mmCOMPUTE_DESTINATION_EN_SE<n>` aliases `mmCOMPUTE_STATIC_THREAD_MGMT_SE<n>` for SE0-SE3 offsets.
- `mmCOMPUTE_PREF_PRI_ACCUM_<n>` aliases `mmCOMPUTE_USER_ACCUM_<n>` for offsets `0x1bc4`-`0x1bc7`.
- `mmCP_RB0_*` aliases older/generic `mmCP_RB_*` names for base, control, read-pointer address, buffer-size mask, and write-pointer registers.
- `mmCP_ME0_PIPE*_PRIORITY` aliases `mmCP_RING*_PRIORITY`, and `mmCP_ME0_PIPE_PRIORITY_CNTS` aliases `mmCP_RING_PRIORITY_CNTS`.

These duplicate offsets appear intentional in a generated register map and should not be deduplicated mechanically.

## Dependencies

This header segment depends on the surrounding generated register-map header for include guards, earlier/later macro definitions, and block continuity. The file-level include guard `_gc_10_1_0_OFFSET_HEADER` is defined before this chunk and closed after the full file.

Likely consumers depend on these macros through AMDGPU register-access infrastructure, especially code that uses `mmREG` plus `mmREG_BASE_IDX` pairs with helper macros such as register read/write wrappers, indirect register access helpers, or generated shift/mask headers. The companion bitfield definitions are not in this offset header; they are typically provided by matching `_sh_mask.h` headers or driver-local constants.

Semantic dependencies visible from naming:

- SQ/SQC/SPI/COMPUTE constants are consumed by shader setup, trap/debug, thread trace, wave scheduling, and queue/dispatch programming paths.
- GCVM/GCMC/GCVML2 constants are consumed by VM fault handling, VMID/context setup, page table programming, TLB/cache control, and protection-fault diagnostics.
- GDS/DB/CB/GB/CC constants are consumed by graphics block initialization, cache/tiling setup, error reporting, and performance/debug paths.
- CP/CPC/CPG/CPF constants are consumed by ring setup, interrupt handling, queue priority, VMID preemption/reset, suspend/resume context save, and command processor diagnostics.

The numeric offsets also depend on the GC 10.1.0 hardware specification. Driver code must include the register map matching the active ASIC generation; using these values for a different GC generation would program the wrong MMIO offsets.

## Risks and Edge Cases

- This range starts in the middle of `gc_sqdec`; `mmSQ_SHADER_TBA_LO` at line 2469 is outside the chunk, while `mmSQ_SHADER_TBA_HI` is inside. Any per-chunk analysis of TBA/TMA pairs must merge with the previous chunk.
- This range ends on `mmCPC_DDID_BASE_ADDR_LO` without the following `mmCPC_DDID_BASE_ADDR_LO_BASE_IDX`, which appears on the next line outside the requested range. This is a chunk-boundary artifact, not a malformed header.
- Alias macros sharing offsets are expected and can represent compatibility names, generic-vs-ring-specific names, or alternate hardware views. Removing or renaming them can break source compatibility even when the numeric offset is unchanged.
- Offset order is mostly increasing within address blocks but includes gaps. Gaps should not be interpreted as missing bugs without comparing against the generated source spec; hardware maps commonly reserve holes.
- Macro names encode hardware semantics but do not encode access width, read/write permissions, reset values, side effects, or bitfields. Consumers must use the matching mask/shift definitions and hardware documentation.
- `BASE_IDX` is uniformly `0` here. That does not prove all GC 10.1.0 blocks are base-index 0 globally; it only describes this generated subset.
- Several register groups contain large numbered windows. Off-by-one edits in these sequences would compile cleanly but misprogram adjacent hardware registers.
- Since this is generated code, hand edits are high-risk. Regeneration from the authoritative ASIC register database is safer than manual changes unless the generator output is known to be wrong.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of `gc_sqdec`, including the address-block comment at line 2425 and immediately related macros such as `mmSQ_SHADER_TBA_LO`.
- The next chunk continues `gc_cppdec`, starting with `mmCPC_DDID_BASE_ADDR_LO_BASE_IDX`, additional `mmCP_DDID_*` aliases, HPD/DDID/MQD/HQD command processor registers, and the rest of the file.
- Matching bitfield mask/shift definitions for the registers in this offset header are outside this chunk, likely in a sibling generated mask header for GC 10.1.0.
- Runtime users of these constants are outside this header. Cross-file research is needed to identify which AMDGPU modules use specific registers such as `mmSQ_THREAD_TRACE_*`, `mmGCVM_CONTEXT*`, `mmCOMPUTE_*`, or `mmCP_*`.
- The generator or source register database that produced this header is not visible in this chunk, so intentional aliases and reserved gaps can only be inferred from naming and layout, not proven from source metadata here.
