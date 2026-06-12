# Chunk Research: chunk_24ec03558920_0016

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 94565-99649

## Scope

This chunk is a middle slice of the generated/static lookup-table region in `bid_binarydecimal.c`. It contains only initializer data for the `static const UINT256 multipliers1_binary128[]` array, whose declaration is visible earlier at line 84609. The table continues beyond this chunk and is followed later by the sibling `multipliers2_binary128[]` table at line 104425.

The chunk starts inside a `UINT256` row that began at line 94564:

- line 94565 supplies the final two 64-bit limbs for the row begun immediately before the requested range.

The chunk ends inside a different `UINT256` row:

- line 99649 begins a row whose remaining limbs continue at line 99650 outside the requested range.

Within the requested range, the visible data is a sequence of `{{ ... }}` aggregate initializers, each representing a 256-bit multiplier as four `uint64` limbs in the local `UINT256` layout.

## APIs and Data Surface

No callable API, macro, typedef, or function body is defined in this chunk. The externally relevant symbol for this chunk is:

- `multipliers1_binary128[]`: `static const UINT256`, declared at line 84609 and populated through this chunk.

Observed consumers in the same source file use this table through indexed lookups:

- `bid32_to_binary128` uses `(multipliers1_binary128 + 5000)[e]` around line 145099.
- `bid64_to_binary128` uses `(multipliers1_binary128 + 5000)[e]` around line 145239.
- `bid128_to_binary128` uses `(multipliers1_binary128 + 5000)[e]` around line 145374.

Those callers pair this table with:

- `breakpoints_binary128[]`, declared at line 64736.
- `exponents_binary128[]`, declared at line 74673.
- `multipliers2_binary128[]`, declared at line 104425.

The chunk itself exposes no public linker symbol because the array is `static const`, but it is part of the implementation contract for decimal BID to IEEE binary128 conversion.

## Control Flow

There is no direct control flow in this line range. The control flow that consumes this data is in the decimal-to-binary128 conversion functions:

1. The converter unpacks a BID decimal input and obtains sign `s`, exponent `e`, coefficient `c`, and precision/normalization state `k`.
2. It checks exact small/integer cases before falling back to the table path.
3. It indexes `breakpoints_binary128` and `exponents_binary128` with `(table + 5000)[e]`.
4. It compares the coefficient against the breakpoint.
5. If the coefficient is within the first interval, it reads `multipliers1_binary128[e + 5000]`; otherwise it reads `multipliers2_binary128[e + 5000]` and adjusts the provisional exponent.
6. It multiplies the decimal coefficient by the selected 256-bit reciprocal multiplier with `__mul_128x256_to_384`.
7. It shifts, rounds with `roundbound_128`, sets inexact status when required, and packages the binary128 result.

This chunk contributes only to step 5 for the first multiplier branch. Any incorrect limb in this chunk changes the reciprocal multiplication used by the downstream rounding path for the corresponding exponent/coefficient interval.

## State and Invariants

The state represented by this chunk is immutable table state:

- Each row is a `UINT256` value encoded as four unsigned 64-bit limbs.
- The array order is semantically significant. Consumers do not search by value; they use direct exponent-indexed lookup with a base offset of `5000`.
- The row at each index must stay aligned with the same index in `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers2_binary128[]`.
- The table is generated/numeric data; there are no inline comments documenting individual rows in this chunk.

Approximate chunk position inside `multipliers1_binary128[]`:

- The table declaration is at line 84609.
- There are 4,977 row starts before line 94565 within this table, so line 94565 completes the row whose zero-based index is approximately 4,976.
- The requested range contains 2,570 visible row starts, but the last one at line 99649 is incomplete in this chunk.
- The full `multipliers1_binary128[]` table continues until just before line 104425, where `multipliers2_binary128[]` begins.

## Dependencies

Local compile-time dependencies:

- `UINT256` and related limb-bearing integer structs/unions must match the aggregate initializer shape used here.
- The compiler must accept large `unsigned long long` constants with the `ull` suffix.
- The file-level arithmetic helpers such as `__mul_128x256_to_384`, `srl256`, and comparison macros must interpret `UINT256.w[]` in the same limb order assumed by the table generator.

Runtime/conversion dependencies:

- `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128` depend on this table for one branch of their exponent-scaled reciprocal multiplication.
- `breakpoints_binary128[]` selects whether `multipliers1_binary128[]` or `multipliers2_binary128[]` is used.
- `exponents_binary128[]` supplies the paired output exponent adjustment.
- `roundbound_128[]` and the rounding mode state determine whether the multiplication result is rounded up after this table contributes the scaled product.

## Risks

- Boundary corruption risk: both requested boundaries split table rows. A chunk-local review cannot validate the first visible row or last visible row without adjacent chunks.
- Alignment risk: adding, deleting, or reordering any row would silently desynchronize `multipliers1_binary128[]` from `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers2_binary128[]`.
- Numeric typo risk: a single wrong 64-bit limb can produce incorrectly rounded binary128 output only for a narrow exponent/coefficient region, making regressions hard to catch without targeted conversion tests.
- Generation provenance risk: the chunk contains no formula or checksum for the literals, so correctness depends on the generator or upstream source used to produce the table.
- Portability risk: the table assumes the local `UINT256` limb order and 64-bit unsigned literal width; changing these low-level representations would require regenerating or reinterpreting the table.

## Unresolved Cross-Chunk References

- The declaration and beginning of `multipliers1_binary128[]` are outside this chunk at line 84609 and earlier chunk ranges.
- The row that line 94565 completes starts at line 94564, outside this requested range.
- The row that starts at line 99649 completes at line 99650, outside this requested range.
- The closing brace and total row count of `multipliers1_binary128[]` are outside this chunk; they must be checked against the later table boundary before `multipliers2_binary128[]` at line 104425.
- The exact generation rule for the multiplier literals is not visible in this chunk.
- The downstream conversion functions that consume this table are outside this range, beginning much later around lines 145031-145452 for decimal-to-binary conversion entry points.
