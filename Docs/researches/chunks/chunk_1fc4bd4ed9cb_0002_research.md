# Chunk Research: chunk_1fc4bd4ed9cb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/amdgpu/navi10_sdma_pkt_open.h`
Line range: 4601-4886

## Scope

This chunk is the end of the Navi10 open SDMA packet definition header. It starts in the middle of the `SDMA_AQL_PKT_COPY_LINEAR` packet macro block, covers the rest of that packet's word-field definitions, then defines the full visible `SDMA_AQL_PKT_BARRIER_OR` packet macro block before closing the include guard with `#endif /* __NAVI10_SDMA_PKT_OPEN_H_ */`.

The file is a generated-style C header of `#define` constants and field-pack helper macros. It contains no functions, structs, declarations, or executable code in this range.

## APIs And Data Defined

The chunk exports preprocessor constants for constructing AQL SDMA packet dwords:

- `SDMA_AQL_PKT_COPY_LINEAR_*` macros for a 16-dword copy-linear packet tail. Visible fields include header `release_fence_scope`, `reserved`, `op`, and `subop`; `reserved_dw1`; 64-bit `return_addr`; 22-bit `count`; `PARAMETER` fields `dst_sw` and `src_sw`; 64-bit source and destination addresses; reserved dwords 10-13; and 64-bit `completion_signal`.
- `SDMA_AQL_PKT_BARRIER_OR_*` macros for a 16-dword barrier-or packet. Visible fields include header `format`, `barrier`, `acquire_fence_scope`, `release_fence_scope`, `reserved`, `op`, and `subop`; `reserved_dw1`; five 64-bit dependent addresses at dwords 2-11; reserved dwords 12-13; and 64-bit `completion_signal`.
- Each field has the same generated macro quartet pattern: `<field>_offset`, `<field>_mask`, `<field>_shift`, and an uppercase packing macro that masks `x` and shifts it into place.

Important packet layout details visible here:

- Both packet families use header word offset 0 and completion signal low/high at offsets 14 and 15.
- `COPY_LINEAR` uses offsets 2-3 for `return_addr`, offset 4 for `count`, offset 5 for `src_sw`/`dst_sw`, offsets 6-9 for source/destination addresses, and offsets 10-13 as reserved dwords.
- `BARRIER_OR` uses offsets 2-11 for five dependent 64-bit addresses, then offsets 12-13 as reserved dwords.
- Header field masks are narrow and shifted into the low command header word: `format` mask `0x000000FF` at shift 0, `barrier` mask `0x00000001` at shift 8, fence scopes mask `0x00000003` at shifts 9 and 11, `reserved` mask `0x00000007` at shift 13, `op` mask `0x0000000F` at shift 16, and `subop` mask `0x00000007` at shift 20.

## Control Flow

There is no runtime control flow in this chunk. Consumers include the header, expand these macros during compilation, and write the resulting bitfields into SDMA packet buffers elsewhere.

The only preprocessor control-flow event in range is the final include-guard close at line 4886. Any code that depends on definitions after this line has no further content in this header.

## State And Data Effects

The macros have no storage and mutate no state by themselves. They encode constants and bit packing operations used by caller code that builds hardware packets.

State effects are indirect and occur only when external SDMA code uses these macros to fill command buffers. In that context, field values can determine packet type, fence semantics, copy size, source/destination addresses, dependent barrier addresses, and completion signal addresses. Incorrect macro values would become hardware-visible packet encoding errors.

## Dependencies

- The header's include guard and global opcode/subopcode constants are defined before this chunk; this range assumes those earlier definitions are present.
- `sdma_v5_0.c` and `sdma_v5_2.c` include `navi10_sdma_pkt_open.h` in this subtree, making these macros available to Navi10/SDMA v5 era driver code.
- The chunk uses only C preprocessor arithmetic and integer literals. It does not depend on Linux kernel types or helper functions.
- The macro names and layout mirror other AMD SDMA packet headers, such as `vega10_sdma_pkt_open.h`; newer SDMA headers may add fields such as CPV or cache policy that are not present in this Navi10 block.

## Risks And Invariants

- The chunk starts mid-packet. Lines before 4601 define earlier `COPY_LINEAR` header fields, including `format`, `barrier`, and `acquire_fence_scope`; a merged report must combine this chunk with the previous chunk to describe the whole packet.
- Packing macros do not validate overflow beyond applying field masks. Callers passing out-of-range values will silently truncate to the mask width.
- Address fields are split into low/high 32-bit words. Callers must supply the correct halves and ordering; these macros do not compose or decompose 64-bit addresses.
- Reserved-field macros allow nonzero values even for reserved dwords/bit ranges. Correct callers should normally write zero unless hardware documentation requires otherwise.
- Because these macros encode hardware packet ABI, changing masks, shifts, offsets, or macro names can break command submission without producing a compile error.
- The `COPY_LINEAR_COUNT_count_mask` is `0x003FFFFF`, so count values are limited to 22 bits by this encoding. Larger sizes require caller-side chunking or a different packet form outside this range.

## Unresolved Cross-Chunk References

- The beginning of `SDMA_AQL_PKT_COPY_LINEAR` is immediately before this chunk and is needed for the complete header-field set.
- The source of truth or generator for these packet layouts is not visible in the chunk.
- The exact runtime builders that use the AQL packet macros are outside this range; direct non-header references to these `SDMA_AQL_PKT_COPY_LINEAR_*` and `SDMA_AQL_PKT_BARRIER_OR_*` prefixes were not visible in the local `amdgpu` C files searched.
- Packet opcode/subopcode numeric constants such as `HEADER_AGENT_DISPATCH`, `HEADER_BARRIER`, `SDMA_OP_AQL_COPY`, and `SDMA_OP_AQL_BARRIER_OR` are defined earlier in the same header, outside this range.
- Hardware semantics for the AQL `return_addr`, dependent addresses, fence scopes, and completion signal are not documented in this chunk and require adjacent driver code or AMD packet documentation.
