# Chunk Research: chunk_1023afc0c5cc_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0_0_pkt_open.h`
Line range: 4515-5672

## Scope

This chunk is the final portion of a generated SDMA v6.0.0 packet layout header. It contains no executable functions, structs, enums, or static state. Its public API is a set of preprocessor constants and builder macros that describe command packet dword offsets, masks, shifts, and `(x & mask) << shift` encoders for AMDGPU SDMA ring packets and AQL packets. The chunk also closes the header guard at line 5672.

The first lines continue an `SDMA_PKT_POLL_REGMEM` definition that began in the previous chunk, so the header word and at least part of that packet's earlier fields are out of range.

## APIs And Packet Definitions

The visible macros follow a strict naming pattern:

- `<PACKET>_<WORD>_<field>_offset` gives the dword index within the packet.
- `<PACKET>_<WORD>_<field>_mask` gives the unshifted field mask.
- `<PACKET>_<WORD>_<field>_shift` gives the bit position inside the dword.
- `<PACKET>_<WORD>_<FIELD>(x)` masks and shifts a caller-supplied value into its packet field position.

Visible packet families and fields:

- `SDMA_PKT_POLL_REGMEM` tail: address low/high dwords, comparison value, mask, and `DW5` polling interval/retry count fields. The packet header and lower line-range setup are outside this chunk.
- `SDMA_PKT_POLL_REG_WRITE_MEM`: header fields `op`, `sub_op`, `cache_policy`, and `cpv`; a 30-bit source register/address field at bits 31:2; and 64-bit destination memory address split into low/high dwords.
- `SDMA_PKT_POLL_DBIT_WRITE_MEM`: header fields `op`, `sub_op`, `ea`, `cache_policy`, and `cpv`; destination memory address; start page at bits 31:4; and page count.
- `SDMA_PKT_POLL_MEM_VERIFY`: header fields `op`, `sub_op`, `cache_policy`, `cpv`, and `mode`; pattern; two comparison address ranges (`cmp0` and `cmp1`, each start/end low/high); record address low/high; and reserved dword 12.
- `SDMA_PKT_ATOMIC`: header fields `op`, `loop`, `tmz`, `cache_policy`, `cpv`, and `atomic_op`; target address low/high; source data low/high; compare data low/high; and loop interval.
- `SDMA_PKT_TIMESTAMP_SET`, `SDMA_PKT_TIMESTAMP_GET`, and `SDMA_PKT_TIMESTAMP_GET_GLOBAL`: timestamp set/get packet macros. Set carries a 64-bit initial value. Get and get-global carry cache policy bits plus a write-back address split as `write_addr_31_3` and `write_addr_63_32`, implying 8-byte alignment in the low dword macro.
- `SDMA_PKT_TRAP` and `SDMA_PKT_DUMMY_TRAP`: header `op`/`sub_op` and a 28-bit interrupt context dword.
- `SDMA_PKT_GPUVM_INV`: VM invalidation header plus payload fields for per-VMID invalidation request bits, flush type, L2/L1 page table selectors, protection fault status clear, request logging, 4 KiB mode, page VA bits 42:12, and page VA bits 47:43.
- `SDMA_PKT_GCR_REQ`: GCR request header plus base and limit VA ranges, split across payload dwords, GCR control bits split across payload 2 and 3, and a VMID field.
- `SDMA_PKT_NOP`: header `op`, `sub_op`, and `count`, plus one data dword macro. The full variable-length interpretation of `count` is not represented in code here.
- `SDMA_AQL_PKT_HEADER`: generic AQL header field encoders for `format`, `barrier`, acquire/release fence scopes, reserved bits, `op`, `subop`, and `cpv`.
- `SDMA_AQL_PKT_COPY_LINEAR`: 16-dword AQL linear copy packet: AQL-style header, reserved dword 1, return address, byte/count field, parameter dword for source/destination swizzle/cache policy, source and destination 64-bit addresses, reserved dwords 10-13, and a completion signal address.
- `SDMA_AQL_PKT_BARRIER_OR`: 16-dword AQL barrier packet: AQL-style header, reserved dword 1, five dependent 64-bit addresses, per-dependent-address cache policy fields packed into dword 12, reserved dword 13, and completion signal address.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is packet construction by consumers: callers combine selected header field macros with address/count/payload macros into sequential command dwords, then submit those dwords to the SDMA engine through code elsewhere in the AMDGPU driver. The macro names encode packet layout order through their `_offset` values.

The important implicit control flow is hardware-side:

- Poll packets wait on or verify register/memory state before writing or recording results.
- Atomic packets may loop according to the `loop` bit and `loop_interval`.
- Timestamp packets either initialize or write SDMA timer values to memory.
- Trap packets signal interrupt/context events.
- GPUVM/GCR packets trigger invalidation/cache-control behavior for VM address ranges.
- AQL copy and barrier packets carry completion signal addresses for queue synchronization.

Those behaviors are not implemented here; this header only exposes bit encoders for the firmware/hardware packet ABI.

## State And Data Model

This chunk defines no C objects and owns no mutable state. State is represented only as encoded bitfields inside SDMA command packets.

Notable state-bearing fields:

- Address state is frequently split into 32-bit low/high macros. Some low fields encode aligned addresses by omitting low bits, such as `addr_31_2`, `addr_31_4`, and `write_addr_31_3`.
- Cache and coherence state appears through `cache_policy`, `l2_policy`, `llc_policy`, `cpv`, `tmz`, and AQL fence scope fields.
- VM invalidation state is encoded by VMID masks, flush type, page-table selector bits, fault-status clear, and virtual-address range components.
- AQL synchronization state is encoded by dependent address arrays and completion signal addresses.

The macros do not validate semantic constraints beyond truncating to the declared mask. Callers must supply properly aligned addresses, valid op/sub-op values, legal cache-policy values, and reserved fields when required by the hardware spec.

## Dependencies

The chunk depends on definitions earlier in the same header for packet opcode and sub-opcode constants such as `SDMA_OP_POLL_REGMEM`, `SDMA_OP_ATOMIC`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_TRAP`, `SDMA_OP_GPUVM_INV`, `SDMA_OP_GCR_REQ`, `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR`. These constants are not in this line range but are required for meaningful header construction.

Consumers are expected to include this header from AMDGPU SDMA packet-emission code. This chunk itself includes no other headers and uses no external functions or types.

## Risks

- The macros silently mask off high bits. Oversized counts, VMID masks, atomic opcodes, cache policies, or address fragments will be truncated rather than rejected.
- Alignment requirements are only implied by shifted low-address fields. Passing a byte address directly to fields like `addr_31_2`, `addr_31_4`, or `write_addr_31_3` without first shifting to the field representation could double-shift or corrupt the encoded address, depending on the consumer convention.
- Reserved fields have macros that can encode arbitrary values. Hardware may require zero for reserved dwords/bits; misuse can create forward-compatibility or command validation issues.
- The generated naming is verbose but mechanically similar. Copy/paste or generator errors would be hard to see in review, especially in repeated AQL header fields and dependent-address pairs.
- This chunk closes the header guard. Any missing continuation from previous chunks, or any extra definitions appended after line 5672, would change include behavior or expose definitions outside the guard.

## Unresolved Cross-Chunk References

- The beginning of `SDMA_PKT_POLL_REGMEM` is outside this chunk. Its header fields and any early packet fields must be resolved from the prior chunk before documenting the complete packet.
- Opcode/sub-opcode constant definitions are earlier in the file and are needed to map `HEADER_OP(x)` and `HEADER_SUB_OP(x)` values to named command types.
- Earlier chunks likely define the copy, write, indirect, fence, semaphore, PTE/PDE, constant-fill, SRBM write, pre-execute, and other SDMA packet families that share conventions with this tail chunk.
- Actual packet emission helpers in AMDGPU source files are outside this header. They determine whether callers pass raw addresses or pre-shifted address fragments to these macros, and whether reserved fields are always zeroed.
- The hardware/firmware specification is not present in this chunk, so semantic meanings of fields such as `cpv`, `ea`, `atomic_op`, `flush_type`, GCR control bits, and AQL fence scopes require cross-reference to earlier comments, other AMDGPU headers, or SDMA documentation.
