# Chunk Research: chunk_0c92b2762d10_0013

Source: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 70893-83428

## Scope

This chunk is entirely static lookup-table data used by decimal-to-binary128 conversion code elsewhere in `bid_binarydecimal.c`. It does not define callable functions, macros, exported symbols, or runtime branches inside the requested lines. The chunk begins in the middle of `breakpoints_binary128`, closes that array, then starts `exponents_binary128` and continues partway through that array.

## APIs And Data Surfaces

- `breakpoints_binary128`: declared before this chunk at line 64736 as `static const UINT128 breakpoints_binary128[]`. Lines 70893-74671 contain the tail of the initializer and the closing `};`.
- `exponents_binary128`: declared at line 74673 as `static const int exponents_binary128[]`. Lines 74673-83428 contain its declaration and first 8,756 integer entries, ending mid-initializer because the array continues past this chunk.
- The data is file-local because both arrays are `static const`. There is no ABI-level export from this chunk.
- `UINT128` comes from libbid internal integer types included through `bid_internal.h`; each breakpoint entry is initialized as two 64-bit limbs using the project convention `{{lo, hi}}`/`w[0]`, `w[1]`.

## Control Flow

There is no executable control flow in this chunk. The control-flow role is indirect:

- Conversion routines later in the file index these arrays with `(array + 5000)[e]`, after clamping or checking decimal exponent `e`.
- The visible later references are in the bid32, bid64, and bid128 to binary128 conversion paths: `m_min = (breakpoints_binary128 + 5000)[e]` and `e_out = (exponents_binary128 + 5000)[e] - k`.
- `breakpoints_binary128` feeds a branch that compares the normalized decimal coefficient with `m_min`; that choice selects one of the binary128 reciprocal multiplier tables and may increment the provisional binary exponent.
- `exponents_binary128` provides the base binary exponent estimate corresponding to the decimal exponent bucket before coefficient normalization correction `k`.

## State And Invariants

- The arrays are immutable static state compiled into the object file.
- The table indexing contract is centered at offset 5000. Entry index `i` corresponds to decimal exponent `e = i - 5000`.
- Within this chunk, `breakpoints_binary128` contributes entries with indexes 6156-9933, corresponding to exponent buckets `e = 1156..4933`. This is the end of the array.
- Within this chunk, `exponents_binary128` contributes entries with indexes 0-8755, corresponding to exponent buckets `e = -5000..3755`. The array continues beyond line 83428.
- `breakpoints_binary128` and `exponents_binary128` must have matching length and matching exponent mapping because later binary128 conversion code indexes both arrays with the same shifted exponent.
- The surrounding table family also includes `multipliers1_binary128` and `multipliers2_binary128`, which must stay aligned with these two arrays for the same exponent domain.

## Dependencies

- Type and limb-layout dependency: `UINT128` and its `w[]` layout from libbid internal headers.
- Arithmetic dependency: later code uses `le128`, `__mul_128x256_to_384`, and binary128 packing helpers with values derived from these tables.
- Rounding dependency: these table values are part of the reciprocal-multiplication path that computes provisional binary128 significands and exponent fields, then applies round/sticky-word rounding.
- Build dependency: because the initializers use `ull` constants, the compiler must support 64-bit unsigned long long constants; this is already assumed throughout libbid.

## Risks

- Off-by-one or missing-entry errors are high impact. The later `(table + 5000)[e]` pattern assumes complete coverage for the clamped/checked exponent interval and matching indexes across all binary128 tables.
- Any manual edit to a single literal can silently change correct rounding for a narrow exponent/coefficient interval.
- The chunk boundary splits both logical data structures: it starts inside `breakpoints_binary128` and ends inside `exponents_binary128`. Reviewing this chunk alone cannot prove table cardinality or alignment for the whole file.
- The table values are opaque generated constants. There is no local checksum, generator reference, or assertion visible in this chunk to validate them.
- Large static data increases object size and makes source review difficult; regression tests need numerical edge cases around breakpoint thresholds rather than line-level inspection alone.

## Unresolved Cross-Chunk References

- The declaration and first 6,156 entries of `breakpoints_binary128` are in earlier chunks.
- The remaining entries and closing brace of `exponents_binary128` are in a later chunk; this chunk ends before the initializer terminates.
- `multipliers1_binary128` starts after `exponents_binary128`, outside this chunk, and `multipliers2_binary128` is also outside this chunk.
- The conversion functions that consume these arrays are much later in the file, around the bid32/bid64/bid128 to binary128 paths.
- The provenance or generation method for the numeric constants is not visible in this chunk.
