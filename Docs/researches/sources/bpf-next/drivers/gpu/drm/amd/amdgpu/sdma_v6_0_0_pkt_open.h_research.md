# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h/chunk-64456a959c15-00001-of-00002_research.md` |
| 2 | 262144-331202 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h/chunk-64456a959c15-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-64456a959c15-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h`

This chunk is a macro-only packet layout header for AMDGPU SDMA v6.0.0. It defines opcode/sub-opcode constants and per-packet bitfield encoders used to assemble SDMA command streams. The file is declarative rather than executable: each packet section names dword positions, field masks, bit shifts, and a helper macro that packs a value into the correct bit position.

Important symbols visible here:
- Global opcode/sub-op constants such as `SDMA_OP_COPY`, `SDMA_OP_WRITE`, `SDMA_OP_PTEPDE`, `SDMA_SUBOP_COPY_LINEAR`, `SDMA_SUBOP_COPY_TILED`, `SDMA_SUBOP_VM_INVALIDATION`.
- Cache / coherency helpers: `SDMA_GCR_*` and `SDMA_DCC_*`, which encode cache invalidation, writeback, and DCC metadata flags.
- Large packet families, each following a consistent scheme:
  - `SDMA_PKT_*_<word>_<field>_offset|mask|shift`
  - `SDMA_PKT_*_<word>_<FIELD>(x)` packing macro
- Visible packet groups cover most SDMA data-movement/control traffic: linear copy variants, tiled/tile-to-tile copies, dirty-page and physical copies, broadcast copies, structured copies, untiled/tiled writes, PTE/PDE update packets, indirect buffers, semaphores, VM invalidation, fences, register/SRBM writes, pre/conditional execute, constant fill, data fill multi, and the beginning of poll-reg/mem.

Dependencies and integration role:
- Depends only on the C preprocessor in this chunk; there are no structs, inline functions, or external includes shown.
- Intended to be included by SDMA command-emission code in the AMDGPU driver so higher-level code can build hardware packets without hardcoding bit positions inline.
- ABI/binary-tooling relevance is high: these macros define the wire format of GPU DMA packets down to bit layout and dword order.

Risks:
- No type safety: all packers are macro expressions, so width/sign mistakes and accidental double evaluation are easy to introduce.
- The naming pattern is regular but very dense; confusing `_offset` (dword index) with `_shift` (bit position) would silently produce invalid packets.
- Variant-specific field widths differ subtly, especially between normal and `*_BC` forms and between linear/tiled/subwindow packets; copy-paste reuse is a realistic source of bugs.
- Some fields use nonzero count shifts or smaller masks, so assuming a uniform “count in bits 0..N” rule would be wrong.
- Because this is a partial chunk, consumers must verify later sections for the rest of `POLL_REGMEM` and any remaining packet definitions before treating it as complete coverage.

Study notes:
- Read this as a hardware packet spec encoded in macros, not as normal C logic.
- For each packet, start from the section header, then map packet dwords in order using the `_offset` constants.
- The most reusable mental model is: opcode/sub-op in header dword 0, then packet-specific geometry/address/count/cache fields in fixed dword slots.
- The `*_BC`, `*_SUBWIN`, `*_T2T`, and `PTEPDE_*` families are the places where field layouts diverge most and deserve careful side-by-side comparison.

### Chunk 2: `chunk-64456a959c15-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h`

This chunk is the tail of a packet-definition header for AMD SDMA 6.0.0. It is purely preprocessor ABI surface: each packet type is described as per-DWORD field metadata (`*_offset`, `*_mask`, `*_shift`) plus a packing macro `FIELD(x)` that inserts a caller-supplied value into the correct bit position.

Purpose and visible packet families:
- Polling/control packets: `SDMA_PKT_POLL_REGMEM`, `POLL_REG_WRITE_MEM`, `POLL_DBIT_WRITE_MEM`, `POLL_MEM_VERIFY`.
- Synchronization/atomic/timestamp packets: `SDMA_PKT_ATOMIC`, `TIMESTAMP_SET`, `TIMESTAMP_GET`, `TIMESTAMP_GET_GLOBAL`.
- Signaling/interrupt packets: `SDMA_PKT_TRAP`, `DUMMY_TRAP`, `NOP`.
- MMU/cache maintenance packets: `SDMA_PKT_GPUVM_INV`, `GCR_REQ`.
- AQL-form packets: `SDMA_AQL_PKT_HEADER`, `AQL_PKT_COPY_LINEAR`, `AQL_PKT_BARRIER_OR`.

Important symbols/configuration visible here:
- Most packet headers carry common control bits such as `op`, `sub_op`, `cpv`, and cache-policy fields.
- Several packet layouts encode split 64-bit addresses via paired `*_LO` / `*_HI` macros.
- Some fields imply alignment/unit requirements via their names and shifts, e.g. `addr_31_2`, `write_addr_31_3`, `addr_31_4`, `base_va_31_7`, `limit_va_31_7`.
- `SDMA_PKT_ATOMIC_HEADER_ATOMIC_OP(x)` exposes the atomic opcode in the header itself, alongside `LOOP`, `TMZ`, and cache-policy bits.
- `SDMA_PKT_GPUVM_INV_*` and `SDMA_PKT_GCR_REQ_*` are the most MMU-sensitive definitions here, exposing flush type, page-table level flags, VMID, and page/VA range encoding.
- AQL packet forms add queue-style synchronization fields such as `barrier`, `acquire_fence_scope`, `release_fence_scope`, `completion_signal`, and dependent-address lists.

Dependencies and integration role:
- No C functions or types appear; dependencies are only standard C preprocessor/bitwise semantics.
- This header is an interface contract for code that emits SDMA command streams. Consumers build 32-bit words by OR-ing these macros together and writing them into a ring/buffer in packet order.
- Because names are hardware-facing and granular, this file is ABI/binary-tooling relevant: any mismatch in masks, shifts, or packet word ordering would change the exact command stream sent to the engine.

Risks visible from the chunk:
- The macros silently truncate to the declared mask width; oversized values lose upper bits without diagnostics.
- Alignment/unit constraints are not enforced. Fields like `addr_31_2` or `base_va_31_7` rely on callers to pre-align addresses correctly.
- Reserved fields/words are exposed but not constrained by code here; callers must know whether to zero them.
- The interface is error-prone for manual packet construction because correctness depends on exact word ordering and combining the right header/payload macros for each packet.
- Address/control fields are often split across multiple words, increasing risk of partial-update or endian/packing mistakes in consumers.

Study notes:
- Read each packet as a fixed DWORD layout: `HEADER` at offset 0, then payload words in increasing `*_offset` order.
- Distinguish “word index” (`*_offset`) from “bit placement within that word” (`*_shift`).
- For AQL packets, compare the shared AQL header schema with the concrete packet bodies (`COPY_LINEAR`, `BARRIER_OR`) to see how queue semantics are layered onto SDMA packet emission.
- For MMU/cache work, focus on `GPUVM_INV` and `GCR_REQ`; for synchronization and signaling, focus on `ATOMIC`, `TIMESTAMP_*`, `TRAP`, and AQL completion/dependency fields.
