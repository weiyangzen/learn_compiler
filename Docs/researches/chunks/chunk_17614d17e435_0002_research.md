# Chunk Research: chunk_17614d17e435_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h`
Line range: 4515-5673

## Overview

This chunk is the tail of the generated SDMA v7.1.0 packet-layout header. It contains preprocessor macros that encode packet dwords for polling, poll-and-write variants, memory verification, atomics, timestamps, traps, GPUVM invalidation, GCR/cache requests, NOPs, and AQL copy/barrier packet formats. There are no functions or runtime branches in the chunk; the behavioral contract is the exact bit layout consumed by SDMA firmware/hardware and by writers in `sdma_v7_1.c` and `mes_v12_1.c`.

The range begins inside the `SDMA_PKT_POLL_REGMEM` packet definition after its header fields, and ends with the file's include guard terminator. Most APIs follow the same generated pattern: `<packet>_<word>_<field>_offset`, `_mask`, `_shift`, and an uppercase field macro that masks the caller input and left-shifts it into the target dword.

## APIs

- `SDMA_PKT_POLL_REGMEM_*` in this chunk provides body words for poll packets: `ADDR_LO/HI` at dwords 1-2, `VALUE` at dword 3, `MASK` at dword 4, and `DW5_INTERVAL` plus `DW5_RETRY_COUNT` at dword 5. Header helpers for op/sub-op/cache/cpv/hdp/func/mem-poll are just before this chunk.
- `SDMA_PKT_POLL_REG_WRITE_MEM_*` defines a poll-register-write-memory packet with header fields `OP`, `SUB_OP`, `CACHE_POLICY`, `CPV`, a 4-byte-aligned source register/address field `SRC_ADDR_ADDR_31_2`, and 64-bit destination address dwords.
- `SDMA_PKT_POLL_DBIT_WRITE_MEM_*` defines a destination write-memory packet with header fields `OP`, `SUB_OP`, `EA`, `CACHE_POLICY`, `CPV`, destination address, `START_PAGE_ADDR_31_4`, and `PAGE_NUM_31_0`.
- `SDMA_PKT_POLL_MEM_VERIFY_*` defines a 13-dword verification packet: header `OP`, `SUB_OP`, `CACHE_POLICY`, `CPV`, `MODE`; a `PATTERN`; two compare address ranges `CMP0` and `CMP1`; a record address; and a reserved dword.
- `SDMA_PKT_ATOMIC_*` defines atomic packet encoding with header fields `OP`, `LOOP`, `TMZ`, `CACHE_POLICY`, `CPV`, and 7-bit `ATOMIC_OP`; 64-bit target address; 64-bit source data; 64-bit compare data; and a 13-bit loop interval.
- `SDMA_PKT_TIMESTAMP_SET_*`, `SDMA_PKT_TIMESTAMP_GET_*`, and `SDMA_PKT_TIMESTAMP_GET_GLOBAL_*` define timestamp packets. SET writes 64-bit initial data into the packet. GET and GET_GLOBAL add `L2_POLICY`, `LLC_POLICY`, `CPV`, and an 8-byte-aligned writeback address split into low bits `31:3` and high bits `63:32`.
- `SDMA_PKT_TRAP_*` and `SDMA_PKT_DUMMY_TRAP_*` encode op/sub-op plus a 28-bit interrupt context dword.
- `SDMA_PKT_GPUVM_INV_*` encodes VM invalidation payloads: request VMID mask, flush type, L2/L1 page table flags, protection-fault status clear, log request, 4K granularity, a split page virtual address (`S`, `PAGE_VA_42_12`, `PAGE_VA_47_43`).
- `SDMA_PKT_GCR_REQ_*` encodes graphics-cache-rinse/cache-control requests: split base VA (`31:7`, `56:32`), `GCR_CONTROL_18_0`, split limit VA (`15:7`, `47:16`, `56:48`), and a 4-bit VMID.
- `SDMA_PKT_NOP_*` defines the NOP header `OP`, `SUB_OP`, a 14-bit burst/count field, and optional `DATA0`.
- `SDMA_AQL_PKT_HEADER_*` defines the common AQL header fields: `FORMAT`, `BARRIER`, acquire/release fence scopes, reserved bits, 4-bit `OP`, 3-bit `SUBOP`, and `CPV`.
- `SDMA_AQL_PKT_COPY_LINEAR_*` defines a 16-dword AQL linear copy packet with AQL header fields, reserved dword 1, return address, 22-bit byte/count field, source/destination swizzle and cache-policy fields, source/destination 64-bit addresses, reserved dwords 10-13, and completion signal address.
- `SDMA_AQL_PKT_BARRIER_OR_*` defines a 16-dword AQL barrier packet with the same header format, five dependent 64-bit signal addresses, packed cache policies for each dependency, reserved dword 13, and completion signal address.

## Control Flow

The macros are expression-only encoders. A caller builds a packet by OR-ing field macros for a dword and writing the dwords in the offsets documented by the `_offset` constants. The macro expansion is always `(((x) & mask) << shift)`, so control flow lives entirely in callers such as `sdma_v7_1_ring_emit_pipeline_sync`, `sdma_v7_1_ring_emit_reg_wait`, `sdma_v7_1_ring_emit_mem_sync`, fence/trap emission, IB padding, and MES queue setup.

The visible call pattern is sequential packet construction. For example, `sdma_v7_1.c` emits `SDMA_PKT_POLL_REGMEM` headers, address/value/mask dwords, then combines `DW5_RETRY_COUNT` and `DW5_INTERVAL`; it emits GCR requests by writing the header followed by payload dwords 1-5; and it pads IBs by using `SDMA_PKT_NOP_HEADER_COUNT` on the first NOP when burst NOPs are enabled.

## State

There is no mutable C state in this header. The encoded state is SDMA command-buffer state: each macro defines how a caller packs one packet field into a 32-bit dword at a packet-relative offset. Important state domains in this chunk include GPU addresses split across low/high dwords, register or page addresses with implied alignment bits omitted, cache policy and coherency bits, VMID and VM invalidation flags, retry/poll timing fields, and AQL completion/dependency signals.

The macros are untyped and do not evaluate hardware side effects themselves. They rely on callers to write the resulting dwords to ring buffers or queue memory in the correct order, with reserved words cleared or set according to the packet contract.

## Dependencies

- The top-of-file opcode/sub-op constants are required for most header dwords, including `SDMA_OP_POLL_REGMEM`, `SDMA_OP_ATOMIC`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_TRAP`, `SDMA_OP_GPUVM_INV`, `SDMA_OP_GCR_REQ`, `SDMA_OP_NOP`, `SDMA_SUBOP_TIMESTAMP_*`, `SDMA_SUBOP_POLL_*`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR`.
- The start of `SDMA_PKT_POLL_REGMEM` is outside this line range. This chunk depends on prior header macros such as `SDMA_PKT_POLL_REGMEM_HEADER_OP`, `SUB_OP`, `CACHE_POLICY`, `CPV`, `HDP_FLUSH`, `FUNC`, and `MEM_POLL`.
- `sdma_v7_1.c` includes this header and uses the poll-regmem, GCR request, trap, and NOP macros directly. `mes_v12_1.c` includes it for SDMA queue packets, including `SDMA_PKT_NOP_HEADER_OP` and write packet macros defined earlier in the same header.
- The packet format depends on SDMA v7.1.0 firmware/hardware ABI. Many names are shared with older generated headers, but field positions are version-specific, especially GCR request layout.
- AQL packet macros depend on HSA/AQL packet semantics for header format, barrier bits, fence scopes, dependency signals, return address, completion signal, and copy parameters.

## Risks

- This is generated, hardware-facing bit layout. A one-bit mask, shift, or offset change can silently corrupt command streams and may only fail on real SDMA execution.
- Alignment is encoded by omitting low address bits in several fields: poll-reg-write source uses `addr_31_2`, timestamp writeback uses `write_addr_31_3`, poll-dbit start page uses `addr_31_4`, GPUVM/GCR fields use page/range bit slices, and GCR base/limit fields start at bit 7. Callers must pass pre-shifted field values that match the macro names, not arbitrary byte addresses unless they have already extracted the named bit range.
- The macros mask away high input bits without diagnostics. Invalid counts, VMIDs, cache policies, atomic opcodes, retry intervals, or address slices can be truncated rather than rejected.
- Some dwords have multiple fields sharing the same offset but different shifts. Callers must OR non-overlapping fields for one dword and must avoid OR-ing alternate meanings or stale reserved bits into the same dword.
- Reserved fields are still exposed as macros for AQL and poll-memory-verify packets. Treating reserved macros as free storage risks incompatibility with firmware or future hardware.
- `SDMA_PKT_GCR_REQ` field layout in this v7.1.0 header differs from nearby SDMA versions visible in the tree. Cross-version copy/paste can select wrong payload dword names or split the VA/control bits incorrectly.
- The range ends at the include guard close, so any tooling that appends more macros below line 5673 would put them outside the guard unless the terminator is moved.

## Unresolved Cross-Chunk References

- The `SDMA_PKT_POLL_REGMEM` packet definition begins before line 4515, so the merged report needs the prior chunk for its header fields and packet section heading.
- Earlier packet definitions in this same header provide copy, write, indirect, fence, semaphore, PTE/PDE, SRBM/register-write, and other macros used beside the packet families in this chunk.
- Opcode/sub-op constants and GCR control helper constants are defined near the top of the file, outside this slice.
- Actual packet emission policy, ring ordering, address validation, VM flush behavior, and timeout handling are in users such as `sdma_v7_1.c`, `mes_v12_1.c`, and lower-level amdgpu ring helpers, not in this macro-only chunk.
- The authoritative SDMA v7.1.0 packet ABI is external to the source slice; this report can identify layout and users but cannot verify the generated values against firmware documentation from within the chunk alone.
