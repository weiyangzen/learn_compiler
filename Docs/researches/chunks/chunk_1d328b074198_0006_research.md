# Chunk Research: chunk_1d328b074198_0006

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 12777-15294

## Scope

This chunk is a contiguous middle segment of the generated `constexpr uint64_t POW10_SPLIT[][5]` table. The table starts at line 59 and continues beyond this range until before `POW10_SPLIT_2` begins at line 35960, so this chunk is not a complete declaration by itself.

The requested range contains 2,518 initializer rows. Every visible line has the same row shape:

```c++
{<uint64_t limb0>u, <uint64_t limb1>u, <uint64_t limb2>u, <uint64_t limb3>u, <uint64_t limb4>u},
```

The values are precomputed unsigned 64-bit limbs for long-double Ryu printf conversion in mega-table mode. Many rows have zero high limbs, which appears intentional for table entries whose represented integer fits in fewer than five 64-bit words.

## APIs And Data Defined

- This chunk contributes rows to the public header-level constant `POW10_SPLIT`.
- The row type is a five-element `uint64_t` aggregate. Consumers load a row into `UInt<MID_INT_SIZE>`, where this header sets `MID_INT_SIZE` to `256 + 64`, matching five 64-bit limbs.
- The table is paired with header constants and offsets defined earlier in the same file: `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, `POW10_OFFSET[]`, and `MID_INT_SIZE`.
- The chunk does not introduce new names, functions, classes, macros, namespaces, or include directives. Its API effect is positional: each row's meaning depends on its exact index in `POW10_SPLIT`.
- Because `POW10_SPLIT` has an inferred first dimension, adding, deleting, or reordering rows changes all later positional table entries without producing a local type error.

## Control Flow

There is no executable control flow in this chunk. The control flow that reaches this data is in `sources/llvm-project/libc/src/__support/float_to_string.h`.

For positive-block table mode, `FloatToString::get_positive_block` computes a coarse exponent bucket and block index, then reads:

```c++
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
```

It then computes `shift_amount = TABLE_SHIFT_CONST + pos_exp - exponent` and passes the mantissa, selected 320-bit table value, and shift to `internal::mul_shift_mod_1e9`. The result is one 9-digit decimal block.

This chunk therefore affects conversion flow only through table lookup results. Any incorrect row can cause wrong decimal digits for the long-double exponent/block combinations that map to that row.

## State And Data Effects

- The chunk has no mutable state and performs no reads, writes, allocation, or initialization with side effects.
- Its data is compile-time `constexpr` storage in a header. Including it in mega-table builds can materially affect binary size because the full long-double table is large.
- Runtime state affected indirectly is the decimal output produced by long-double formatting paths. The selected row becomes the multiplicative fixed-point approximation used to compute a base-1e9 digit block.
- The position of this chunk inside `POW10_SPLIT` is part of the state contract. `POW10_OFFSET[idx]` values from the same header must continue to point at the correct rows after all preceding chunks are assembled.

## Dependencies

- `hdr/stdint_proxy.h` supplies fixed-width integer types used by the table declaration.
- `<stddef.h>` supplies `size_t` for the surrounding constants.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- `float_to_string.h` depends on `POW10_SPLIT`, `POW10_OFFSET`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` for table-mode positive exponent/block conversion.
- The table row representation depends on `src/__support/big_int.h` through `UInt<MID_INT_SIZE>`, which must accept assignment or construction from a five-limb aggregate row.
- The mathematical contract comes from the Ryu Printf algorithm described in `float_to_string.h`: rows approximate powers needed to evaluate `floor((mantissa * 2^exponent) / 10^i) % 10^9` using fixed-point table multiplication.

## Risks And Invariants

- Exact row order is critical. There are no per-row labels, so a one-line insertion/deletion silently shifts every later lookup.
- Each row must contain exactly five unsigned 64-bit limbs. A missing limb or extra value would be caught by compilation, but a transposed or wrong numeric limb would compile and produce wrong formatted output.
- Numeric suffixes are part of type safety. The `u` suffix keeps values unsigned; removing it can introduce signed-literal diagnostics or portability problems for values above signed 64-bit range.
- Zero limbs are common and should not be treated as missing data. In this range, 1,135 row lines contain at least one `0u`.
- The rows are generated-looking constants. Manual edits are high risk because correctness is not locally derivable from neighboring rows.
- The table is only used in the mega long double table configuration. Other configurations may use integer calculation or dyadic-float paths, so tests must explicitly exercise the table mode to validate this data.
- Bounds safety is cross-table: `POW10_OFFSET[idx] + block_index` must remain inside `POW10_SPLIT`. This chunk alone cannot prove that invariant.

## Unresolved Cross-Chunk References

- The start of `POW10_SPLIT` at lines 59-12776 is outside this chunk and determines the absolute index of the first row here.
- Rows after line 15294 continue the same `POW10_SPLIT` initializer; the row at line 15295 is the immediate successor and must remain adjacent.
- The closing brace and semicolon for `POW10_SPLIT` are outside this chunk, before line 35960.
- `POW10_OFFSET[]` is defined earlier in the file and maps exponent buckets to row ranges; this chunk cannot identify which specific `idx`/`block_index` pairs correspond to its rows without counting all previous rows against those offsets.
- `float_to_string.h` contains the consuming algorithm and conditional compilation paths; this chunk only exposes the table data, not the call sites or tests.
- The generator or source script for these constants is not visible in this chunk, so the authoritative derivation of each limb value remains external.
