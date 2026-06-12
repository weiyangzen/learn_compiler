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
