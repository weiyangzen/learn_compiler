# Chunk Research: chunk_da14999f01c0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h`  
Line range: 1-4514

## Scope and Purpose

This chunk is the first 4514 lines of AMDGPU's generated/open SDMA v6.0.0 packet definition header. It exposes preprocessor constants and bitfield-packing macros used by the SDMA v6/v7 driver code to build 32-bit packet dwords for ring writes and indirect buffers. There are no C functions, structs, global variables, or executable statements in this range.

The chunk starts with the MIT-style AMD copyright block and include guard, defines SDMA opcode and subopcode numeric values, defines shared GCR and DCC helper macros, and then defines packet-specific field encoders for most copy, write, PTE/PDE, synchronization, register, fill, and polling packet formats. The requested range ends inside the `SDMA_PKT_POLL_REGMEM` section at the `ADDR_LO` word comment, before the address/data/mask/retry field macros for that packet.

## APIs

The API surface is entirely macro-based:

- Opcode constants: `SDMA_OP_NOP`, `SDMA_OP_COPY`, `SDMA_OP_WRITE`, `SDMA_OP_INDIRECT`, `SDMA_OP_FENCE`, `SDMA_OP_TRAP`, `SDMA_OP_SEM`, `SDMA_OP_POLL_REGMEM`, `SDMA_OP_COND_EXE`, `SDMA_OP_ATOMIC`, `SDMA_OP_CONST_FILL`, `SDMA_OP_PTEPDE`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_SRBM_WRITE`, `SDMA_OP_PRE_EXE`, `SDMA_OP_GPUVM_INV`, `SDMA_OP_GCR_REQ`, and `SDMA_OP_DUMMY_TRAP`.
- Subopcode constants for timestamp, copy, write, PTE/PDE, memory increment, multi-fill, poll/write/verify, and VM invalidation packet variants.
- AQL header constants: `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR`.
- GCR control helpers such as `SDMA_GCR_GL2_WB`, `SDMA_GCR_GL2_INV`, `SDMA_GCR_GL1_INV`, `SDMA_GCR_GLI_INV(x)`, and range/sequence helpers.
- DCC metadata helpers such as `SDMA_DCC_DATA_FORMAT(x)`, `SDMA_DCC_NUM_TYPE(x)`, `SDMA_DCC_READ_CM(x)`, `SDMA_DCC_WRITE_CM(x)`, `SDMA_DCC_MAX_COM(x)`, and `SDMA_DCC_MAX_UCOM(x)`.
- Packet field helpers following a consistent generated naming scheme:
  `SDMA_PKT_<PACKET>_<WORD>_<FIELD>_offset`, `_mask`, `_shift`, and a value-packing macro `SDMA_PKT_<PACKET>_<WORD>_<FIELD>(x)`.

All field-packing macros in this chunk use the same basic expression shape: mask the caller-provided value to the field width, then shift it to the field position. Callers are expected to combine multiple macros with bitwise OR and write the resulting dword to an SDMA ring or IB.

Packet sections defined in this chunk:

- Copy linear and variants: `SDMA_PKT_COPY_LINEAR`, `SDMA_PKT_COPY_LINEAR_BC`, `SDMA_PKT_COPY_DIRTY_PAGE`, `SDMA_PKT_COPY_PHYSICAL_LINEAR`, `SDMA_PKT_COPY_BROADCAST_LINEAR`.
- Linear subwindow variants: `SDMA_PKT_COPY_LINEAR_SUBWIN`, `SDMA_PKT_COPY_LINEAR_SUBWIN_LARGE`, `SDMA_PKT_COPY_LINEAR_SUBWIN_BC`.
- Tiled and broadcast copy variants: `SDMA_PKT_COPY_TILED`, `SDMA_PKT_COPY_TILED_BC`, `SDMA_PKT_COPY_L2T_BROADCAST`, `SDMA_PKT_COPY_T2T`, `SDMA_PKT_COPY_T2T_BC`, `SDMA_PKT_COPY_TILED_SUBWIN`, `SDMA_PKT_COPY_TILED_SUBWIN_BC`, `SDMA_PKT_COPY_STRUCT`.
- Write variants: `SDMA_PKT_WRITE_UNTILED`, `SDMA_PKT_WRITE_TILED`, `SDMA_PKT_WRITE_TILED_BC`, `SDMA_PKT_WRITE_INCR`.
- Page-table and register update packets: `SDMA_PKT_PTEPDE_COPY`, `SDMA_PKT_PTEPDE_COPY_BACKWARDS`, `SDMA_PKT_PTEPDE_RMW`, `SDMA_PKT_REGISTER_RMW`, `SDMA_PKT_SRBM_WRITE`.
- Execution/control/synchronization packets: `SDMA_PKT_INDIRECT`, `SDMA_PKT_SEMAPHORE`, `SDMA_PKT_MEM_INCR`, `SDMA_PKT_VM_INVALIDATION`, `SDMA_PKT_FENCE`, `SDMA_PKT_PRE_EXE`, `SDMA_PKT_COND_EXE`.
- Fill/polling packets started or completed here: `SDMA_PKT_CONSTANT_FILL`, `SDMA_PKT_DATA_FILL_MULTI`, and the beginning of `SDMA_PKT_POLL_REGMEM`.

## Control Flow

There is no runtime control flow in this header. The only compile-time flow is the include guard:

- `__SDMA_V6_0_0_PKT_OPEN_H_` prevents duplicate macro definitions when included more than once in a translation unit.
- The closing `#endif` is outside this chunk because the full file continues past line 4514.

The effective runtime flow is in consumers such as `sdma_v6_0.c` and `sdma_v7_0.c`. Those files use the macros to append packet dwords to SDMA rings in the exact packet order required by the hardware. For example, driver code writes a header dword with `SDMA_PKT_COPY_LINEAR_HEADER_OP(...)`, then writes packet payload dwords built from the corresponding address, count, control, and retry macros.

## State and Data Model

This chunk does not allocate or mutate C state. Its "state" is a compile-time namespace of constants that encode the SDMA packet ABI:

- Numeric op/subop values select hardware packet classes.
- Each packet section models a sequence of 32-bit dwords by naming word offsets (`HEADER`, `COUNT`, `PARAMETER`, `DW_3`, address words, etc.).
- Address fields are generally split into low/high 32-bit dwords or smaller aligned slices such as address bits `31_0`, `63_32`, or similar ranges.
- Copy/fill/write packets expose count fields with packet-specific widths and shifts. Some count fields are byte counts; others are element, dword, or packed counts depending on the packet type.
- Memory-routing/cache/security attributes appear repeatedly as fields such as `tmz`, `cpv`, `encrypt`, `sw`, `cache_policy`, `mtype`, `l2_policy`, `llc`, `gcc`, `sys`, `snoop`, `gpa`, `ha`, and `memlog_clr`.
- Tiled and subwindow packets encode geometry and layout state including `x`, `y`, `z`, width, height, depth, pitch, slice pitch, swizzle mode, dimension, mip level/count, element size, DCC fields, and broadcast destination addresses.
- Synchronization/control packets encode VMIDs, trap context, fence address/data, semaphore address/reference, indirect-buffer address/size, VM invalidation engine ids and acknowledgement bits, and conditional/pre-execution controls.

Because these macros are pure textual substitutions, the compiler does not enforce packet length, field compatibility, or whether a given field belongs to the op/subop combination being emitted. Correctness depends on the caller writing the expected dword sequence.

## Dependencies

Direct dependencies inside the chunk are minimal:

- Standard C preprocessing and integer constant expression support.
- No included headers are required by this header itself.
- No type names, functions, or symbols from other headers are referenced.

Visible repository consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`, which includes this header for SDMA 6.x packet emission.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c`, which also includes this header for SDMA 7.0 packet emission and locally adds an SDMA7-only constant-fill compression field.

These consumers combine this header with the broader AMDGPU driver infrastructure: `amdgpu_ring_write`, IB builders, VM invalidation paths, fence emission, polling waits, SRBM writes, firmware/ring setup, and device-generation-specific register headers. The packet macros here are therefore hardware ABI dependencies for the code paths that submit work to SDMA engines.

Related headers for other generations exist in the same directory, such as older `*_sdma_pkt_open.h` headers and later `sdma_v7_1_0_pkt_open.h`. Those files share the generated macro style but have generation-specific field layouts, widths, and packet availability.

## Risks and Edge Cases

The main risk is ABI drift. These macros encode hardware packet layouts directly; changing a mask, shift, or word offset can silently generate malformed command streams. Such errors may surface as GPU hangs, VM faults, bad copies, synchronization failures, or memory corruption rather than normal compile-time failures.

Several packet families have similar names but different layouts and count semantics. For example, base linear copy, broadcast copy, physical linear copy, dirty-page copy, block-compressed copy, and large subwindow copy each have different field widths and payload dword sequences. Reusing a macro from a similarly named packet in the wrong packet stream can produce a valid C expression but an invalid SDMA packet.

The header often uses a packet's generic header macros only for field placement, not necessarily for semantic packet identity. Consumers sometimes call `SDMA_PKT_COPY_LINEAR_HEADER_OP(...)` to place an opcode for non-copy packets because the `op` field occupies the same header bits. That is convenient but weakens readability and can hide packet-specific differences.

All field helpers mask input values rather than validating them. Overwide inputs are truncated silently. This is particularly risky for addresses, geometry, pitch/slice pitch, retry intervals, VMID fields, and count fields with non-obvious units or shifted encodings.

The macro expressions do not cast to a fixed unsigned type. In normal AMDGPU usage values are written as `uint32_t` dwords, but callers passing signed or wider expressions still rely on C integer promotion and truncation rules at the assignment/write site.

Security and memory routing bits are exposed as ordinary packet fields. Mis-setting `tmz`, `cpv`, `encrypt`, system/GPA/snoop flags, or cache policy fields can alter whether memory is treated as encrypted, coherent, host-visible, or GPU-local. Those consequences are determined by the SDMA hardware and surrounding driver policy, not by this header.

The requested chunk boundary is itself a risk for research completeness: line 4514 cuts the file in the middle of the `SDMA_PKT_POLL_REGMEM` packet section. Any analysis of polling packet payload layout must continue in the next chunk.

## Unresolved Cross-Chunk References

- `SDMA_PKT_POLL_REGMEM` begins at line 4468 and is incomplete at line 4514. The address, value, mask, retry count, interval, and any remaining fields are defined after this chunk.
- Later packet sections after this range define additional poll variants, atomics, timestamp packets, trap/dummy trap, GPUVM invalidation, GCR request, NOP, and AQL packet macros. Some opcode/subopcode constants introduced at the top of this chunk are only fully mapped to packet field macros after line 4514.
- The include guard closes after the requested range, so this chunk alone is not a complete standalone header.
- Consumer behavior in `sdma_v6_0.c` and `sdma_v7_0.c` depends on packet order and dword counts that are not expressed in this header. The exact call-site sequencing and any validation belong to those source files, not to this chunk.
- Generation-specific differences remain unresolved without comparing this header to adjacent SDMA packet headers. The chunk shows the v6.0.0/v7.0 shared macro ABI but not whether every field is valid for every ASIC that includes it.
