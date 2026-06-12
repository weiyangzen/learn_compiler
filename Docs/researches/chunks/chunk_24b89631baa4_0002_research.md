# Chunk Research: chunk_24b89631baa4_0002

Source path: `sources/gcc/libgcc/soft-fp/bitintpow10.h`
Line range: 4852-4947

## Scope

This chunk is the final segment of the generated `static unsigned short pow10_offs[]` table. It contains offset entries for decimal powers commented as `185` through `256`, then stride entries for `512` through `5888`, and finally an `End` sentinel entry before closing the table initializer.

## APIs and Data

- `pow10_offs[]`: Static unsigned-short offset table declared earlier in the same file. This chunk contributes the tail of the initializer and the terminating sentinel.
- `BIL_OFF(x, y)`: Macro used at every entry in this chunk. It is not defined in this header; the including source `bitintpow10.c` defines it according to `_BitInt` limb width. For 64-bit limbs it selects `x`; for 32-bit limbs it selects `y`.
- `pow10_limbs[]`: Not defined in this chunk, but the offsets in this chunk index into that table. Each adjacent pair of selected offsets defines the slice length for one precomputed power-of-10 limb sequence.

The visible entries are monotonic in both columns. The final sentinel is `BIL_OFF (4016, 7889)`, making it the exclusive end offset for the last real table entry (`5888`) and the overall limb-table length for the selected limb width.

## Control Flow

There is no executable control flow inside this chunk. The control behavior is table-driven in the including implementation:

- For `n <= 256`, callers use `pow10_offs[n]` and `pow10_offs[n + 1]` to copy one precomputed `pow10_limbs` slice.
- For larger `n`, callers decompose the exponent into a 256-step component and a low 8-bit component, then use offset ranges around `m + 255` and `n` to select two precomputed slices for multiplication.
- The `End` row supports range-length computation for the final precomputed chunk by providing the exclusive upper bound.

## State and Invariants

- The table state is compile-time static data only.
- Entry comments identify logical exponents or the sentinel, but correctness depends on entry order, not on the comments.
- Adjacent offsets must remain consistent with the actual number of `UBILtype` elements emitted into `pow10_limbs[]` under both 64-bit and 32-bit limb layouts.
- Values must fit in `unsigned short`; the largest visible selected values are `4016` and `7889`, which do fit.
- This chunk closes the `pow10_offs[]` initializer with `};`; downstream chunks do not extend this array.

## Dependencies

- Depends on earlier file content for the `pow10_offs[]` declaration at line 4666 and preceding entries ending at logical power `184`.
- Depends on the generated `pow10_limbs[]` table earlier in `bitintpow10.h`; every offset here must point at a valid boundary inside that array.
- Depends on macros from `bitintpow10.c`: `BIL_OFF`, plus the broader limb representation macros that determine how `pow10_limbs[]` is laid out.
- Runtime users depend on `__bid_pow10bitint`/`__dpd_pow10bitint` in `bitintpow10.c`, with the public declaration in `bitint.h`.

## Risks

- Off-by-one edits to any value would corrupt later slice length calculations and can cause wrong powers of 10, out-of-bounds reads, or truncated multiplication operands.
- The two offset columns are architecture-dependent. Updating only one column would break either 32-bit or 64-bit `_BitInt` limb configurations.
- The sparse tail entries (`512`, `768`, ..., `5888`) must align with the larger precomputed powers emitted in `pow10_limbs[]`; their logical comments are used by humans to audit decomposition logic.
- The sentinel must remain present because consumers compute lengths by subtracting adjacent offsets, including the last real entry.

## Unresolved Cross-Chunk References

- Earlier chunks must describe the generation comment and full `pow10_limbs[]` data that these offsets index.
- Earlier chunks must verify the beginning and middle of `pow10_offs[]`, especially the transition from dense entries `0..256` to sparse entries by 256.
- The including implementation in `bitintpow10.c` is outside this chunk; its exponent decomposition and `BIL_OFF` definitions are inferred from local references and need coverage in that file's own research.
