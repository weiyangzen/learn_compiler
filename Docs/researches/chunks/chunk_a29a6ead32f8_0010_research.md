# Chunk Research: chunk_a29a6ead32f8_0010

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 55386-60464

## Scope

This chunk is a contiguous middle slice of the `static const UINT256 multipliers2_binary80[]` lookup table, which is compiled only inside `#if __ENABLE_BINARY80__`. The table starts at line 44946 and ends at line 64730, so this range contains no function bodies or macro definitions; it is purely constant data for BID decimal to 80-bit binary floating-point conversion.

The chunk begins exactly at a table entry start and ends on the first line of another table entry. Counting entry starts from the array initializer, lines 55386-60464 cover table indices 5246 through 7785, corresponding to decimal exponent slots `e = 261` through `e = 2800` under the consumer expression `(multipliers2_binary80 + 4985)[e]`. The final visible entry at line 60464 is incomplete in this chunk; its remaining initializer words continue after the requested range.

## APIs And Entry Points

No callable API is defined in this line range. The exposed artifact is part of the file-local constant:

- `multipliers2_binary80[]`: an array of `UINT256` values, each initialized as four 64-bit unsigned limbs with `ull` suffixes.

The table is consumed by the binary80 conversion entry points outside this chunk:

- `bid32_to_binary80`
- `bid64_to_binary80`
- `bid128_to_binary80`

All three consumers choose between `multipliers1_binary80` and `multipliers2_binary80` after comparing a normalized decimal coefficient against `breakpoints_binary80`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow involving this data occurs in the three binary80 conversion routines:

1. The BID input is unpacked into sign `s`, decimal exponent `e`, coefficient `c`, and binary normalization adjustment `k`.
2. Very large decimal exponents trigger immediate overflow handling; very small exponents are clamped to `-4985`.
3. The routines load `m_min = (breakpoints_binary80 + 4985)[e]` and `e_out = (exponents_binary80 + 4985)[e] - k`.
4. If `c <= m_min`, they use `multipliers1_binary80`; otherwise they use `multipliers2_binary80` and increment `e_out`.
5. The chosen `UINT256` multiplier is multiplied by the normalized 128-bit coefficient with `__mul_128x256_to_384`.
6. The product is shifted, rounded with `roundbound_128`, checked for underflow/overflow, and packaged as a binary80 result.

This chunk therefore participates only in the second branch of the breakpoint decision, for exponent slots in the visible table-index range.

## State And Data Effects

The chunk contributes read-only static data. It has no direct writes, no exception flag updates, and no mutable global state.

Indirect state effects occur when a conversion routine uses one of these constants:

- The selected multiplier affects the provisional significand `c_prov` produced from the reciprocal multiplication.
- The same branch increments `e_out`, so the multiplier value and exponent table value must remain coordinated.
- The resulting round and sticky words drive `INEXACT_EXCEPTION` and `UNDERFLOW_EXCEPTION`.
- If rounding spills into the next binade, `e_out` can be incremented again; if `e_out >= 32767`, `OVERFLOW_EXCEPTION | INEXACT_EXCEPTION` is raised.

## Dependencies

This table slice depends on type and macro definitions earlier in the file or included BID headers:

- `UINT256`, represented through a `.w` limb array layout compatible with nested aggregate initializers.
- `UINT128` and `UINT384`, used with this table by the conversion routines.
- `__ENABLE_BINARY80__`, which gates all binary80 tables and conversion APIs.
- Arithmetic and comparison macros used by consumers: `le128`, `__mul_128x256_to_384`, `srl256`, and `lt128`.
- Neighboring binary80 tables: `breakpoints_binary80`, `exponents_binary80`, and `multipliers1_binary80`.
- Rounding and packaging support: `roundbound_128`, `return_binary80`, `return_binary80_ovf`, and the exception flag macros.

The table's indexing contract is external to this chunk: consumers offset each binary80 table by `4985`, so array index `i` must match decimal exponent `e = i - 4985` across all four binary80 tables.

## Risks And Invariants

- The chunk is dense generated numeric data. A single changed limb can cause silent wrong rounding for a specific decimal exponent/coefficient region.
- The four-limb order must match `UINT256`'s expected word order and the multiplication macro's interpretation of `r.w[0]` through `r.w[3]`.
- `multipliers2_binary80` must stay aligned with `breakpoints_binary80`, `exponents_binary80`, and `multipliers1_binary80`. Insertions or deletions in only one table would shift every subsequent exponent mapping.
- Values in this table are used only when the normalized coefficient is above the matching breakpoint. If a breakpoint or multiplier pair is inconsistent, the conversion may choose the wrong binade and compensate with an incorrect `e_out`.
- The line range ends inside an initializer entry. Any merged report must join this boundary with the following chunk before treating the last visible entry as complete.
- The data is under `#if __ENABLE_BINARY80__`; builds with binary80 disabled neither compile nor use this chunk.

## Unresolved Cross-Chunk References

- The start of `multipliers2_binary80[]`, including its declaration and earlier exponent slots, is before this chunk.
- The end of the current table entry beginning at line 60464, the remainder of the table, and the closing `#endif` are after this chunk.
- The numeric-generation method or proof for the reciprocal constants is not visible in this chunk.
- The conversion routines that consume these entries are much later in the file, around the binary80 BID conversion section.
- The definitions of `UINT256`, exception flags, rounding modes, and return/unpack macros are outside the requested range.
