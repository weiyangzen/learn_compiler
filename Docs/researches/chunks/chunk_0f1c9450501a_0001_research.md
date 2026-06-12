# Chunk Research: chunk_0f1c9450501a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h`
Line range: 1-4514

## Scope

This chunk is the beginning and major body of `sdma_v7_1_0_pkt_open.h`, a generated-style AMDGPU SDMA packet layout header. It starts with the license and include guard, declares SDMA opcode/subopcode constants, cache/DCC helper bit macros, then defines packet word/field macros for SDMA v7.1.0 command streams.

The requested range ends at line 4514 inside the `SDMA_PKT_POLL_REGMEM` section. It includes only that packet's header-field macros and the `ADDR_LO` word comment; the actual address/value/mask/retry field macros continue after the chunk.

## APIs And Data Defined

- Header guard: `__SDMA_V7_1_0_PKT_OPEN_H_`.
- Top-level SDMA opcodes: `SDMA_OP_NOP`, `COPY`, `WRITE`, `INDIRECT`, `FENCE`, `TRAP`, `SEM`, `POLL_REGMEM`, `COND_EXE`, `ATOMIC`, `CONST_FILL`, `PTEPDE`, `TIMESTAMP`, `SRBM_WRITE`, `PRE_EXE`, `GPUVM_INV`, `GCR_REQ`, and `DUMMY_TRAP`.
- Subopcode constants for timestamp, copy variants, write variants, PTE/PDE, memory increment/fill, poll/write/verify, and VM invalidation.
- AQL header constants: `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR`.
- GCR control helpers such as `SDMA_GCR_GL2_WB`, `SDMA_GCR_GL2_INV`, `SDMA_GCR_GLM_INV`, `SDMA_GCR_GL1_INV`, and shifted range/sequence helpers.
- DCC metadata helpers: `SDMA_DCC_DATA_FORMAT`, `NUM_TYPE`, `READ_CM`, `WRITE_CM`, `MAX_COM`, and `MAX_UCOM`.
- Packet field macro families included in full before the boundary:
  `SDMA_PKT_COPY_LINEAR`, `COPY_LINEAR_BC`, `COPY_DIRTY_PAGE`, `COPY_PHYSICAL_LINEAR`, `COPY_BROADCAST_LINEAR`, `COPY_LINEAR_SUBWIN`, `COPY_LINEAR_SUBWIN_LARGE`, `COPY_LINEAR_SUBWIN_BC`, `COPY_TILED`, `COPY_TILED_BC`, `COPY_L2T_BROADCAST`, `COPY_T2T`, `COPY_T2T_BC`, `COPY_TILED_SUBWIN`, `COPY_TILED_SUBWIN_BC`, `COPY_STRUCT`, `WRITE_UNTILED`, `WRITE_TILED`, `WRITE_TILED_BC`, `PTEPDE_COPY`, `PTEPDE_COPY_BACKWARDS`, `PTEPDE_RMW`, `REGISTER_RMW`, `WRITE_INCR`, `INDIRECT`, `SEMAPHORE`, `MEM_INCR`, `VM_INVALIDATION`, `FENCE`, `SRBM_WRITE`, `PRE_EXE`, `COND_EXE`, `CONSTANT_FILL`, and `DATA_FILL_MULTI`.
- `SDMA_PKT_POLL_REGMEM` is partially included: `HEADER_OP`, `HEADER_SUB_OP`, `HEADER_CACHE_POLICY`, `HEADER_CPV`, `HEADER_HDP_FLUSH`, `HEADER_FUNC`, and `HEADER_MEM_POLL` are visible; the payload word macros are not.

The public surface is entirely preprocessor macros. For each packet field, the header usually emits three metadata constants (`*_offset`, `*_mask`, `*_shift`) and one packer macro (`*_FIELD(x)`) that masks the caller value and shifts it into a 32-bit packet dword.

## Control Flow

There is no executable C control flow in this chunk. The control flow is implicit in how AMDGPU command emitters combine these macros to serialize SDMA packets into rings or indirect buffers.

Visible consumer patterns elsewhere in the same driver family include:

- SDMA ring operations write packet headers with `SDMA_PKT_COPY_LINEAR_HEADER_OP(...)` even for non-copy packets, relying on the common opcode bit position in dword 0.
- `sdma_v7_0_ring_emit_ib` emits `SDMA_OP_INDIRECT`, then base address, IB length, and CSA address dwords using `SDMA_PKT_INDIRECT_*`.
- `sdma_v7_0_ring_emit_mem_sync` builds a `SDMA_OP_GCR_REQ` packet using `SDMA_GCR_*` flags and `SDMA_PKT_GCR_REQ_PAYLOAD*` macros.
- `sdma_v7_0_ring_emit_hdp_flush`, `sdma_v7_0_ring_emit_pipeline_sync`, and register wait helpers emit `SDMA_OP_POLL_REGMEM` headers with `HDP_FLUSH`, `FUNC`, and `MEM_POLL` bits, then write address/reference/mask/retry dwords from the continuation of this packet definition.
- Fence and trap emission use `SDMA_OP_FENCE`, `SDMA_PKT_FENCE_HEADER_MTYPE`, address dwords, data dword, and optionally `SDMA_OP_TRAP`.
- VM update helpers use copy/write/PTEPDE macros to populate IBs for page-table updates.
- Buffer copy helpers use `SDMA_PKT_COPY_LINEAR_*`, `TMZ`, `CPV`, and optional `SDMA_DCC_*` metadata dwords for compressed/decompressed copy behavior.

## State And Data Effects

- This chunk declares no storage and mutates no state by itself.
- Its macros determine the binary command stream written into SDMA rings and IBs. Incorrect masks, shifts, offsets, or opcode values can change GPU-visible state by causing the SDMA engine to execute the wrong command, target the wrong memory address, use the wrong cache policy, or wait on the wrong condition.
- The `*_offset` constants document expected packet dword positions. Many call sites write raw dwords in order rather than indexing by these offsets, so packet length and field ordering remain an external invariant.
- Header packer macros mask values before shifting; out-of-range caller values are truncated silently. This is intentional for bitfield packing but can hide invalid inputs.
- GCR and DCC helper macros are state-affecting when consumed: GCR flags drive cache writeback/invalidation behavior, while DCC fields affect compressed copy metadata.

## Dependencies

- Included by SDMA/MES implementation files that emit SDMA v7.1.0 command streams. In this tree, `mes_v12_1.c` includes this specific header; closely related SDMA v7 code uses the same macro naming pattern and packet semantics.
- The macros depend on the hardware packet ABI for AMD SDMA v7.1.0. The header contains no generated-source marker beyond the repetitive structure, so the authoritative generator or hardware spec is outside this chunk.
- Consumers depend on Linux/AMDGPU ring and IB helpers such as `amdgpu_ring_write`, `amdgpu_ib`, `lower_32_bits`, `upper_32_bits`, fence/VM helpers, and copy-flag definitions.
- Some packet sections in this chunk are paired with op/subop constants defined at the top of the file. Example: copy packet variants depend on `SDMA_OP_COPY` plus `SDMA_SUBOP_COPY_*`; write packets depend on `SDMA_OP_WRITE` plus `SDMA_SUBOP_WRITE_*`.
- Cross-file consistency is required with adjacent SDMA packet headers for other ASIC revisions, because shared SDMA code often uses common macro names under different included headers.

## Risks And Invariants

- The chunk boundary is not semantically complete: line 4514 starts the `SDMA_PKT_POLL_REGMEM` `ADDR_LO` word, but its field macros start at line 4515. Any per-chunk parser must not conclude that `POLL_REGMEM` has only a header.
- Common header fields must stay aligned across packet types. Call sites often use `SDMA_PKT_COPY_LINEAR_HEADER_OP` to build headers for `COND_EXE`, `INDIRECT`, `FENCE`, `TRAP`, `POLL_REGMEM`, `SRBM_WRITE`, and other packets because opcode bits are consistently dword 0 bits 7:0.
- Macro arguments are evaluated once in these definitions, but no macro casts to a fixed unsigned width. Callers should pass integer values suitable for 32-bit dword construction.
- Many field names are reused with packet-specific prefixes. Refactoring or search/replace can easily update one packet family while leaving equivalent fields in another packet family stale.
- Silent masking can turn invalid values into apparently valid command fields. This is especially relevant for VMIDs, cache policies, subops, retry counts, swizzle fields, and address bit slices.
- Address macros split 64-bit GPU addresses into low/high dwords or narrower bit slices. Consumers must preserve required alignment, reserved bits, and packet-specific address scaling.
- Hardware-visible packet definitions are high risk to edit manually. Small bit-position mistakes can manifest as hangs, memory corruption, missed fences, or cache coherency bugs.
- The `SDMA_PKT_CONSTANT_FILL_HEADER_COMPRESS` macro is not present in this chunk; related SDMA v7 code defines it locally for sdma7. That suggests this open packet header may not cover every SDMA7-specific field used by all consumers.

## Unresolved Cross-Chunk References

- The rest of `SDMA_PKT_POLL_REGMEM` is outside this range: `ADDR_LO`, `ADDR_HI`, `VALUE`, `MASK`, and `DW5` retry/interval macros continue after line 4514.
- Later packet definitions are outside this chunk, including `POLL_REG_WRITE_MEM`, `POLL_DBIT_WRITE_MEM`, `POLL_MEM_VERIFY`, `ATOMIC`, timestamp packets, traps, GPUVM invalidation, `GCR_REQ`, `NOP`, and AQL packet definitions.
- The closing include guard is after this range, so this chunk alone is not a complete header.
- The hardware specification or generator that produced these mask/shift values is not visible.
- Full consumer coverage requires checking the implementation files that include this header directly and any build-time include selection for SDMA v7.1.0 ASICs.
