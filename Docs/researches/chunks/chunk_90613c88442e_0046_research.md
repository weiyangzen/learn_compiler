# Chunk Research: chunk_90613c88442e_0046

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 113925-116434

## Scope

This chunk is a slice of LLVM libc's generated long-double Ryu/printf constant header. It contains data rows only: 2,510 initializers for the `constexpr uint64_t POW10_SPLIT_2[][5]` table. There are no functions, types, branches, macros, namespace opens/closes, include directives, or comments inside the requested range.

Each visible row has five unsigned integer limbs. The first four entries are 64-bit limbs and the final entry is a smaller high limb used with `UInt<MID_INT_SIZE>`, where `MID_INT_SIZE` is declared earlier in the file as 320 bits. The file-level constants that give this table meaning are outside the chunk: `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, `POW10_OFFSET_2[130]`, and `MIN_BLOCK_2[130]`.

The range begins and ends inside `POW10_SPLIT_2`. With the first data row of `POW10_SPLIT_2` at line 35961, this chunk covers table positions `p = 77964..80473`.

## APIs And Data Defined

The exported API surface is the compile-time table data itself:

- `POW10_SPLIT_2[p]` returns a five-limb unsigned integer constant used for negative decimal blocks in table mode.
- Rows are addressed indirectly through `POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, not by source line.
- The source range contains no named declarations of its own; it extends a declaration that starts earlier at `constexpr uint64_t POW10_SPLIT_2[][5] = {`.

Visible rows map to these negative-exponent buckets:

- `idx = 123`: partial bucket tail. Visible table positions `77964..78157`, covering `block_index = 1570..1763` with `MIN_BLOCK_2[123] = 522`. Earlier rows for this bucket are in prior chunks.
- `idx = 124`: complete bucket. Visible table positions `78158..79408`, covering `block_index = 527..1777` with `MIN_BLOCK_2[124] = 527`.
- `idx = 125`: partial bucket head. Visible table positions `79409..80473`, covering `block_index = 531..1595` with `MIN_BLOCK_2[125] = 531`. Later rows for this bucket continue after the chunk.

The underlying mathematical role is to provide precomputed scaled constants for extracting 9-digit base-10 blocks after the decimal point from binary floating-point values. The paired offset and minimum-block tables compress away known-zero leading and trailing areas for each exponent bucket.

## Control Flow

There is no executable control flow in this chunk. Runtime or constexpr control flow exists in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`.

In the generic `FloatToString<T>::get_negative_block` table path, control flow around this table is:

1. Only negative binary exponents use the negative table; non-negative exponents return zero for negative blocks.
2. `idx = -exponent / IDX_SIZE` selects a coarse exponent bucket of 128 binary-exponent values.
3. Blocks before `MIN_BLOCK_2[idx]` return zero without reading `POW10_SPLIT_2`.
4. The table row index is computed as `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. If `p >= POW10_OFFSET_2[idx + 1]`, all lower blocks are known zero and the function returns zero.
6. Otherwise `val = POW10_SPLIT_2[p]` is multiplied by the explicit mantissa and shifted by `TABLE_SHIFT_CONST + (-exponent - idx * IDX_SIZE)`.
7. The resulting wide integer is reduced modulo `1e9` by `internal::mul_shift_mod_1e9` to produce one 9-digit decimal block.

This chunk therefore contributes only when a lookup lands in `p = 77964..80473`, which corresponds to negative-exponent buckets 123 through 125.

## State And Data Effects

The chunk has no mutable state, allocation, I/O, volatile access, or side effects. Its state contribution is immutable `constexpr` data compiled into the binary when `ryu_long_double_constants.h` is included.

The data participates in floating-point-to-decimal conversion state through these external values:

- the input floating-point mantissa and exponent extracted by `fputil::FPBits`;
- the requested decimal `block_index`;
- table metadata from `POW10_OFFSET_2` and `MIN_BLOCK_2`;
- the fixed scaling shift `TABLE_SHIFT_CONST`;
- `UInt<MID_INT_SIZE>` arithmetic in `float_to_string.h`.

Changing any row in this chunk changes decimal digits for the covered negative-exponent/block combinations. Because each returned block contains up to nine decimal digits, a single bad limb can produce localized formatting errors, rounding differences, or incorrect zero/non-zero decisions in downstream formatting code.

## Dependencies And Integration

- `hdr/stdint_proxy.h` and `<stddef.h>` provide integer and size types used by this header.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is enabled.
- The generic table path in `FloatToString<T>` depends on `POW10_SPLIT_2`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `BlockInt`, `EXP10_9`, and `internal::mul_shift_mod_1e9`.
- `sources/llvm-project/libc/src/__support/big_int.h` supplies the `UInt<N>` operations used to consume the five-limb constants.
- The long-double specialization in `float_to_string.h` normally uses a separate fixed-point algorithm unless `LIBC_COPT_FLOAT_TO_STR_NO_SPECIALIZE_LD` changes which implementation is active; with the mega-table path enabled, `MIN_BLOCK_2` is also used for long-double zero-block estimation.

## Risks And Invariants

- Numeric fidelity is the main invariant. The row values are generated constants; manual edits are hard to audit and may compile while silently corrupting formatted output.
- Row order is semantically significant. Offsets index by absolute row position, so inserting, deleting, or reordering rows would desynchronize `POW10_OFFSET_2` and every later bucket.
- The chunk starts mid-bucket and ends mid-bucket. Local completeness checks are not meaningful without adjacent chunks.
- Every row must retain exactly five unsigned integer initializers compatible with `uint64_t[5]`.
- The final limb is stored in a `uint64_t` slot even though visible values are much smaller. Treating it as a decimal block or count would be incorrect; it is a high limb of the scaled wide integer.
- `MIN_BLOCK_2` and `POW10_OFFSET_2` enforce bounds before table access. Any mismatch between these metadata arrays and this table can create wrong zero-block answers or out-of-range reads.
- The table is only one of several conversion strategies selected by compile-time flags. Tests that do not enable the mega-table or generic long-double path may not exercise these rows.

## Unresolved Cross-Chunk References

- The declaration start of `POW10_SPLIT_2`, its first 77,964 rows, and the start of bucket `idx = 123` are before this chunk.
- The remainder of bucket `idx = 125`, later buckets, the closing brace, and the include guard close are after this chunk.
- The generator or provenance for these constants is not visible in the requested range; validating the exact limbs requires the generation logic or an independent recomputation.
- The full behavior depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, and consumer code in `float_to_string.h`, all outside the line range.
- Formatting-level effects depend on callers of `FloatToString`, printf/strfrom conversion code, rounding policy, and compile-time configuration flags outside this chunk.
