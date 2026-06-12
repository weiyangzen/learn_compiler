# Research: sources/gcc/libgcc/soft-fp/bitintpow10.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_04096856ebd8_0001: lines 1-4851
- chunk_24b89631baa4_0002: lines 4852-4947

## Synthesized Findings

### chunk_04096856ebd8_0001 lines 1-4851

# Chunk Research: chunk_04096856ebd8_0001

Source path: `sources/gcc/libgcc/soft-fp/bitintpow10.h`  
Line range: 1-4851

## Scope

This chunk covers the prologue and generated data for GCC libgcc soft-fp decimal `_BitInt` power-of-10 support. The file is a generated header included by `bitintpow10.c`; it is not a standalone API header with include guards. Lines 1-152 document the generator program, lines 153-4664 define the full visible `pow10_limbs` table, and lines 4666-4851 begin the `pow10_offs` offset table but stop before that table is complete.

## APIs And Data Exports

- `static UBILtype pow10_limbs[]`: file-local array emitted into the including translation unit. It stores precomputed limb sequences for decimal powers used to build `10^n` in `_BitInt` limb form.
- `static unsigned short pow10_offs[]`: file-local offset table into `pow10_limbs`. This chunk includes entries from exponent/index `0` through `184`; later entries and the `End` sentinel are outside the requested line range.
- Generator-only comment block: includes a GMP-based C helper that prints the table definitions. This code is inside a comment and is not compiled as part of libgcc, but it is the reproducibility recipe for the constants.

The concrete macro API used by the tables is supplied by the including C file, not this header:

- `BIL_VAL(x)` casts a literal to `UBILtype`.
- `BIL_PAIR(x, y)` packs two 32-bit words into one 64-bit limb or emits two 32-bit limbs with target byte order.
- `BIL_SET2` through `BIL_SET15` order multi-limb initializer lists according to `__LIBGCC_BITINT_ORDER__`.
- `BIL_OFF(x, y)` selects the 64-bit-limb or 32-bit-limb offset member for `pow10_offs`.

## Generated Table Shape

The generator comment describes two families of table entries:

- Direct entries for `10^0` through `10^256`.
- Coarser multiplier entries for `10^512`, `10^768`, ..., `10^5888`.

The visible `pow10_limbs` table follows that shape exactly. The first entries are single-limb constants (`10^0` through `10^9`). From `10^10` upward, entries use `BIL_PAIR` and then increasingly large `BIL_SETn` groups as powers require more limbs. For entries at and above `10^64`, the generated comments note implicit low zero bits that are omitted from the stored limb sequence. For the coarse entries, each generated value represents a power with many trailing zero bits omitted; the final visible coarse entry in this chunk is `10^5888`, followed by the closing brace of `pow10_limbs`.

The `pow10_offs` table starts immediately after `pow10_limbs`. Its entries are cumulative offsets into `pow10_limbs` for each stored power. `BIL_OFF(64_bit_offset, 32_bit_offset)` keeps one source initializer portable across 64-bit and 32-bit `_BitInt` limb widths. At line 4851, the last in-range offset entry is:

- exponent/index `184`: `BIL_OFF (792, 1488)`

The following offset entries for `185` onward, the coarse power offsets, and the sentinel are in the next chunk.

## Control Flow

There is no runtime control flow in the compiled part of this chunk; it is static data initialization. Runtime behavior is driven by `bitintpow10.c`, which includes this header after defining the `BIL_*` macros and uses:

- `pow10_limbs[pow10_offs[n]]` and `pow10_offs[n + 1] - pow10_offs[n]` for direct `n <= 256` lookups.
- `pow10_limbs[pow10_offs[m + 255]]` and a second direct lookup for `n & 255` when composing larger powers by multiplication.

The generator comment has its own control flow:

- Initializes GMP integers and offset arrays.
- Emits direct powers from `0` to `256`, multiplying by `10` each step and dividing by `2^256` every 64 decimal exponents to omit known zero bits.
- Emits coarse entries from `512` to `6111` in steps of `256`, multiplying by the retained base power each iteration.
- Verifies the expected count with `if (l != 279) abort();`.
- Prints the `pow10_offs` table and final sentinel.

## State And Invariants

- The table data is immutable static storage once compiled into `bitintpow10.c`.
- `pow10_limbs` and `pow10_offs` are tightly coupled: every offset difference must match the number of target limbs emitted by the corresponding `BIL_VAL`/`BIL_PAIR`/`BIL_SETn` expansion.
- The table intentionally omits least significant zero limbs. Runtime callers reconstruct placement by separately computing `low_zeros` from the exponent.
- The generator stores both 64-bit and 32-bit cumulative offsets. This is necessary because a `BIL_PAIR` is one limb on 64-bit targets but two limbs on 32-bit targets, and some leading half-limb cases change the count.
- `pow10_offs` is declared as `unsigned short`; the full file's sentinel values must remain within that range for both limb modes. The visible next-chunk sentinel from the source is `BIL_OFF (4016, 7889)`, which fits.

## Dependencies

- Compiled dependencies are inherited from the including translation unit: `soft-fp.h`, `bitint.h`, `UBILtype`, `USItype`, `SItype`, `BIL_TYPE_SIZE`, `BITINT_END`, `__LIBGCC_BITINT_ORDER__`, and `__BITINT_MAXWIDTH__`.
- The generated initializers depend on macro definitions in `bitintpow10.c`; this header cannot be parsed successfully on its own.
- Runtime consumers include `__bid_pow10bitint` in `sources/gcc/libgcc/soft-fp/bitintpow10.c`, and indirect decimal float/_BitInt conversion files that call that function.
- Regenerating the constants depends on GMP (`gmp.h`, `mpz_*`, `gmp_sprintf`) and the generator logic preserved in the opening comment.

## Risks

- Manual edits to any literal, `BIL_SETn` grouping, or offset can silently corrupt decimal conversion results. The data is large enough that review by inspection is weak; regeneration or independent numeric validation is safer.
- The split between this chunk and the next chunk occurs inside `pow10_offs`. This chunk alone cannot validate total offset count, final sentinel, or all coarse-power offsets.
- The header relies on include-context macros and target configuration. Using it outside `bitintpow10.c` or changing macro expansion order can alter array layout.
- Endianness-sensitive `BIL_SETn` ordering means initializer order is semantic, not cosmetic. Reformatting that changes nesting or argument order is dangerous.
- The omitted-zero-limb scheme depends on runtime `low_zeros` calculations staying consistent with generator omissions every 64 exponents and every 256-exponent coarse multiplier.

## Unresolved Cross-Chunk References

- Completion of `pow10_offs` entries `185` through the `End` sentinel is outside this range.
- Whole-file validation needs the next chunk to confirm the final offset count and the relationship between the last `pow10_limbs` element and `pow10_offs` sentinel.
- The compiled macro definitions and `__bid_pow10bitint` implementation live in `bitintpow10.c`; this chunk only shows the generated table side.
- The generator comment claims support through powers up to `6111`, while this chunk's visible `pow10_limbs` comments stop at `5888`; the remaining coverage is resolved by composing coarse powers with direct `0..255` powers in `bitintpow10.c`, not by additional limb table entries in this header.


### chunk_24b89631baa4_0002 lines 4852-4947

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

