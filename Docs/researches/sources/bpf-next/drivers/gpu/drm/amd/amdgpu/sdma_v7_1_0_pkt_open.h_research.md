# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h/chunk-6c18e6bbf88f-00001-of-00002_research.md` |
| 2 | 262144-331210 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h/chunk-6c18e6bbf88f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6c18e6bbf88f-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h` (partial chunk)
- Purpose: C preprocessor packet-layout header for AMDGPU SDMA 7.1.0. It defines opcode/subopcode constants plus per-packet bitfield packing macros used to assemble SDMA command dwords exactly as the hardware ABI expects.
- Important symbols/configuration: top-level opcodes such as `SDMA_OP_COPY`, `SDMA_OP_WRITE`, `SDMA_OP_INDIRECT`, `SDMA_OP_FENCE`, `SDMA_OP_SEM`, `SDMA_OP_PTEPDE`, `SDMA_OP_GPUVM_INV`, and subops like `SDMA_SUBOP_COPY_LINEAR`, `SDMA_SUBOP_COPY_TILED`, `SDMA_SUBOP_PTEPDE_COPY`, `SDMA_SUBOP_VM_INVALIDATION`. Global helpers include `SDMA_GCR_*` cache/global-coherency request bits and `SDMA_DCC_*` metadata-compression helpers.
- Macro pattern: each field has `_offset` (dword index), `_mask`, `_shift`, and a final packing macro, e.g. `SDMA_PKT_COPY_LINEAR_HEADER_OP(x)`. This chunk shows many packet families: linear/tiled copies, broadcast variants, subwindow copies, write packets, PTE/PDE copy/RMW, indirect buffers, semaphores, fences, VM invalidation, conditional execution, constant/data fill, and the start of `SDMA_PKT_POLL_REGMEM`.
- Dependencies: no C types or functions here; callers depend entirely on the preprocessor interface. Real dependency is external and ABI-level: emit code elsewhere must populate dwords with the exact widths, shifts, and packet word ordering defined here.
- Integration role: this header is the low-level contract between amdgpu SDMA ring emitters and SDMA hardware/firmware. The visible packet set spans memory movement, page-table maintenance, sync primitives, register writes, cache/TLB invalidation, and indirect execution, so it likely underpins most SDMA command-stream construction for this IP version.
- Risks: macros do not validate range, signedness, or word width; out-of-range values silently truncate via masks. Similar packet families differ in subtle ways (`BC` vs non-`BC`, `count` masks/shifts, depth/rect field widths, cache-policy locations), which makes copy/paste bugs likely. Security/coherency bits such as `TMZ`, `CPV`, `SNOOP`, `GPA`, `SYS`, `GCC`, and DCC/meta fields are easy to mis-set and would change runtime semantics materially.
- Study notes: treat `_offset` as the emitted dword slot and the final macro as the OR-able bitfield contribution for that slot. Compare families side by side when researching behavior: non-BC tiled packets use `swizzle_mode`, while BC variants expose older tiling knobs like `array_mode`, `pipe_config`, `bank_w/h`, and `tilesplit_size`. This chunk ends mid-definition of `SDMA_PKT_POLL_REGMEM`, so later packet definitions, if any, are not visible here.

### Chunk 2: `chunk-6c18e6bbf88f-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v7_1_0_pkt_open.h`

This chunk is the back half of a macro-only packet-definition header for SDMA v7.1.0. It encodes bitfield layouts for multiple SDMA packet types by exposing four macros per field: `*_offset`, `*_mask`, `*_shift`, and a packing helper like `FOO_BAR(x)`.

Purpose and integration role:
- Defines the binary command format used when driver code builds SDMA packet streams.
- Serves as ABI-critical hardware encoding data rather than executable logic; consumers combine these macros into dwords written to rings/queues.
- Covers packet families for polling, atomic ops, timestamps, traps, GPUVM invalidation, GCR requests, NOPs, and AQL-formatted SDMA packets.

Important symbols and visible packet groups:
- Polling/control packets: `SDMA_PKT_POLL_REGMEM_*`, `SDMA_PKT_POLL_REG_WRITE_MEM_*`, `SDMA_PKT_POLL_DBIT_WRITE_MEM_*`, `SDMA_PKT_POLL_MEM_VERIFY_*`.
- Synchronization/atomic/timing: `SDMA_PKT_ATOMIC_*`, `SDMA_PKT_TIMESTAMP_SET_*`, `SDMA_PKT_TIMESTAMP_GET_*`, `SDMA_PKT_TIMESTAMP_GET_GLOBAL_*`.
- Interrupt/VM/cache maintenance: `SDMA_PKT_TRAP_*`, `SDMA_PKT_DUMMY_TRAP_*`, `SDMA_PKT_GPUVM_INV_*`, `SDMA_PKT_GCR_REQ_*`.
- Basic control: `SDMA_PKT_NOP_*`.
- AQL packet support: `SDMA_AQL_PKT_HEADER_*`, `SDMA_AQL_PKT_COPY_LINEAR_*`, `SDMA_AQL_PKT_BARRIER_OR_*`.

Configuration/details worth studying:
- Header fields repeatedly expose control bits such as `op`, `sub_op`, `cache_policy`, `cpv`, plus packet-specific flags like `tmz`, `atomic_op`, `mode`, `l2_policy`, `llc_policy`, and `vmid`.
- Multiword address payloads are split into `*_ADDR_LO` and `*_ADDR_HI` fields, with some low bits omitted in the field name (`addr_31_2`, `write_addr_31_3`, `addr_31_4`), implying alignment requirements at the packet format level.
- `SDMA_PKT_GPUVM_INV_*` and `SDMA_PKT_GCR_REQ_*` are especially hardware-facing: they encode VM invalidation scope, page VA fragments, flush flags, cache hierarchy bits, and VMID.
- AQL definitions add queue-style synchronization semantics such as `barrier`, `acquire_fence_scope`, `release_fence_scope`, dependent signal addresses, and completion signal addresses.

Dependencies:
- No visible C functions, structs, or includes in this chunk; dependency is purely on C preprocessor macro expansion.
- Effective consumers must already know packet assembly order and how to OR field macros into the correct dword positions.

Risks:
- Field helpers silently truncate via mask, so out-of-range values compile but lose bits.
- Misreading names like `addr_31_2` or `page_va_42_12` can produce misaligned or shifted addresses.
- Reserved words/fields appear frequently; writing nonzero values there may violate hardware expectations.
- Because this file defines wire-format constants, any typo in mask/shift/op selection would cause runtime GPU command corruption rather than a compile-time failure.

Study notes:
- Read each packet as a fixed dword layout: offsets are dword indices, while `mask` and `shift` define the bit slice inside that dword.
- The AQL packet macros are structurally different from classic SDMA packets and likely map to queue-dispatched SDMA work rather than direct ring commands.
- `#endif /* __SDMA_V7_1_0_PKT_OPEN_H_ */` shows this chunk reaches the end of the header.
