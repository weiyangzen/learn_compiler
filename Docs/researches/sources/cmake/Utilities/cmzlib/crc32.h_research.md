# Research: sources/cmake/Utilities/cmzlib/crc32.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fa2e665e19f2_0001: lines 1-4187
- chunk_bd9fe0c149e5_0002: lines 4188-8371
- chunk_e102b576ffe7_0003: lines 8372-9446

## Synthesized Findings

### chunk_fa2e665e19f2_0001 lines 1-4187

# Chunk Research: chunk_fa2e665e19f2_0001

Source path: `sources/cmake/Utilities/cmzlib/crc32.h`  
Line range: 1-4187

## Scope And Role

This chunk is the first part of generated `crc32.h`, a zlib CRC-32 lookup-table header emitted by `crc32.c` when `MAKECRCH` is enabled. It contains static table data only: no functions, loops, mutable variables, or executable statements appear in this header slice. The data is selected by preprocessor constants `W` and `N` and is included by `sources/cmake/Utilities/cmzlib/crc32.c` when static CRC tables are used instead of `DYNAMIC_CRC_TABLE`.

The chunk provides:

- The unconditional 256-entry little-endian byte CRC table `crc_table`.
- The optional 256-entry big-endian word table `crc_big_table`, with separate `W == 8` and `W == 4` forms.
- All table variants for `N == 1`.
- All table variants for `N == 2`.
- The start of the `N == 3 && W == 8` variant, including its complete `crc_braid_table` and the beginning of its `crc_braid_big_table`.

The chunk ends mid-initializer inside `crc_braid_big_table` for `N == 3 && W == 8`; that declaration is not syntactically complete within this chunk.

## APIs And Data Declarations

Visible declarations:

- `local const z_crc_t FAR crc_table[]` at lines 5-57.
  - Unconditional table of 256 32-bit CRC values for byte-at-a-time CRC updates.
  - `crc32.c` uses this table for basic CRC update steps and for tail/unrolled byte processing.

- `local const z_word_t FAR crc_big_table[]` under `#ifdef W`.
  - `W == 8` branch at lines 61-149 stores 64-bit `z_word_t` constants such as `0x9630077700000000`.
  - `W == 4` branch at lines 151-205 stores 32-bit high-byte-oriented values such as `0x96300777`.
  - These values are byte-swapped forms of the base CRC table and support big-endian word processing.

- `local const z_crc_t FAR crc_braid_table[][256]`.
  - For `N == 1 && W == 8`: lines 213-629, eight 256-entry rows.
  - For `N == 1 && W == 4`: lines 1323-1531, four 256-entry rows.
  - For `N == 2 && W == 8`: lines 1751-2167, eight 256-entry rows.
  - For `N == 2 && W == 4`: lines 2861-3069, four 256-entry rows.
  - For `N == 3 && W == 8`: starts at line 3289 and closes at line 3705, eight 256-entry rows.

- `local const z_word_t FAR crc_braid_big_table[][256]`.
  - For `N == 1 && W == 8`: lines 631-1319, eight 256-entry rows of 64-bit shifted constants.
  - For `N == 1 && W == 4`: lines 1533-1741, four 256-entry rows.
  - For `N == 2 && W == 8`: lines 2169-2857, eight 256-entry rows.
  - For `N == 2 && W == 4`: lines 3071-3279, four 256-entry rows.
  - For `N == 3 && W == 8`: starts at line 3707 and continues beyond line 4187.

The declarations rely on `local`, `z_crc_t`, `z_word_t`, and `FAR` being defined before inclusion. In the visible repo, `crc32.c` includes `zutil.h` before including/using these tables, and `zutil.h` supplies the zlib-local type and storage macros.

## Preprocessor Control Flow

The header has compile-time, not runtime, control flow:

1. Lines 1-57 always define `crc_table`.
2. Lines 59 onward are guarded by `#ifdef W`; if `W` is not defined, this chunk contributes no word or braid tables.
3. Inside `#ifdef W`, lines 61-207 choose one `crc_big_table` initializer:
   - `#if W == 8` emits a 64-bit table.
   - `#else /* W == 4 */` emits a 32-bit table. The branch comment implies only `W == 4`, but the preprocessor condition itself is a generic `else`; correctness depends on `crc32.c` constraining `W`.
4. The `N` variants are mutually selected through separate `#if N == <value>` blocks:
   - Lines 209-1745 cover `N == 1`.
   - Lines 1747-3283 cover `N == 2`.
   - Lines 3285 onward cover `N == 3`, partially visible here.
5. Each `N` block then switches on `W == 8` versus the `else /* W == 4 */` branch. For `W == 8`, the generated arrays have eight rows; for `W == 4`, they have four rows.

`crc32.c` defines `N` in the range 1..6 and defines or undefines `W` based on platform and integer-type availability. Its static generation path writes all `N` and `W` branches into this header so a single generated file can support multiple compile targets.

## Runtime Integration

At runtime, this header is passive data consumed by `crc32.c`:

- `crc_table` drives byte updates such as `(crc >> 8) ^ crc_table[(crc ^ *buf++) & 0xff]`.
- `crc_big_table` is used by big-endian word CRC helpers such as `crc_word_big()`.
- `crc_braid_table[k][byte]` is used for little-endian braided CRC word processing.
- `crc_braid_big_table[k][byte]` is used for big-endian braided CRC word processing.

The tables match the braided CRC algorithm described in `crc32.c`: data is processed in `N` interleaved braids, each word containing `W` bytes. For `W == 8`, the generated table row count is eight because each word has eight byte positions. For `W == 4`, the row count is four. For `N == 1`, `N == 2`, and the visible part of `N == 3`, this chunk contains the precomputed constants needed for the corresponding compile-time algorithm shape.

## State

This chunk declares only `local const` table state. There is no mutable state in the header slice.

Relevant state implications:

- Static-table builds compile these constants into the translation unit.
- Dynamic-table builds in `crc32.c` instead allocate mutable arrays and generate the same logical data at startup via `make_crc_table()` and `braid()`.
- The same symbol names are repeated across mutually exclusive `#if N == ...` branches. Only one branch should be active for a valid build, so no duplicate definition should occur when `N` is constrained correctly.
- The table data is deterministic and generated; manual edits risk desynchronizing the static table path from the dynamic generation path.

## Dependencies

Internal dependencies visible from this chunk:

- `W` controls whether word and braided tables are compiled and whether 64-bit or 32-bit word constants are used.
- `N` controls the selected braided-table family.
- `z_crc_t` must be a CRC-sized unsigned integer type capable of holding 32-bit constants.
- `z_word_t` must match `W`: 64-bit for `W == 8`, 32-bit for `W == 4`.
- `FAR` and `local` must be defined before this header is included.

Dependencies visible in nearby `crc32.c`:

- `crc32.c` defines `N` defaulting to `5`, validates `1 <= N <= 6`, and chooses `W` based on `Z_TESTW`, architecture, and integer type availability.
- `MAKECRCH` generation writes this header from `make_crc_table()` and `braid()`, emitting both `W` branches and all `N` values 1..6.
- The static-table path uses this generated header; the `DYNAMIC_CRC_TABLE` path rebuilds equivalent arrays at runtime.

## Risks And Edge Cases

- The chunk boundary occurs at line 4187 inside `N == 3 && W == 8` `crc_braid_big_table`. Any per-file analysis must merge later chunks before judging syntax or table completeness.
- The `#else /* W == 4 */` branches are comments, not guards. If an unsupported `W` value reached this header, it would select the `else` data incorrectly. `crc32.c` is responsible for constraining `W`.
- Static table correctness depends on generated constants matching the generation algorithm in `crc32.c`. Hand-edited constants could create CRC mismatches that only appear for specific `N`, `W`, endian, and buffer-length combinations.
- The static-table object size is large because this generated header carries all `N` variants. Preprocessor selection limits active compiled data, but source maintenance and chunked research must account for repeated declarations.
- Endian behavior is table-sensitive. `crc_braid_table` and `crc_braid_big_table` are distinct and are used by different runtime branches in `crc32.c`; swapping or truncating these data sets would affect only some architectures or runtime endian modes.
- `N == 1` and `N == 2` are fully visible here, but the default `N` in `crc32.c` is `5`; the default platform path depends on later chunks, not this chunk.

## Unresolved Cross-Chunk References

- The `N == 3 && W == 8` `crc_braid_big_table` initializer begins at line 3707 and continues past line 4187. Later chunks must confirm its closing braces, final rows, and following `#else /* W == 4 */` branch.
- The remaining generated variants for `N == 3 && W == 4`, `N == 4`, `N == 5`, and `N == 6` are outside this chunk.
- The final `#endif` closing the top-level `#ifdef W` is outside this chunk.
- The optional combine table after the `#ifdef W` region, visible only near the end of the file, is outside this chunk.
- Whole-file behavior requires correlating this generated static data with `crc32.c` include placement and with the dynamic generation path, which is not contained in `crc32.h` itself.


### chunk_bd9fe0c149e5_0002 lines 4188-8371

# Chunk Research: chunk_bd9fe0c149e5_0002

Source path: `sources/cmake/Utilities/cmzlib/crc32.h`
Line range: 4188-8371

## Scope Summary

This chunk is a generated-data region from `crc32.h`, the zlib CRC table header generated automatically by `crc32.c`. It contains no executable statements, function definitions, or public API declarations. Its externally visible effect is to provide conditional `local const ... FAR` table definitions consumed by the CRC implementation that includes this header.

The requested range starts in the middle of a `crc_braid_big_table` initializer for `N == 3 && W == 8` and ends in the middle of a later `crc_braid_big_table` initializer for `N == 6 && W == 8`. The chunk therefore cannot be understood as a standalone syntactic unit; several declarations and preprocessor scopes open before or continue after the requested lines.

## APIs And Data Definitions

Visible table declarations in this chunk include:

- Continuation of `local const z_word_t FAR crc_braid_big_table[][256]` for the `N == 3`, `W == 8` branch. The declaration begins before this chunk at line 3707 and closes at line 4395.
- `local const z_crc_t FAR crc_braid_table[][256]` for the `N == 3`, `W == 4` branch at lines 4399-4607.
- `local const z_word_t FAR crc_braid_big_table[][256]` for the `N == 3`, `W == 4` branch at lines 4609-4817.
- `local const z_crc_t FAR crc_braid_table[][256]` for the `N == 4`, `W == 8` branch starting at line 4827.
- `local const z_word_t FAR crc_braid_big_table[][256]` for the `N == 4`, `W == 8` branch, closing before the `W == 4` branch at line 5933.
- `local const z_crc_t FAR crc_braid_table[][256]` for the `N == 4`, `W == 4` branch at lines 5937-6145.
- `local const z_word_t FAR crc_braid_big_table[][256]` for the `N == 4`, `W == 4` branch at lines 6147-6355.
- `local const z_crc_t FAR crc_braid_table[][256]` for the `N == 5`, `W == 8` branch starting at line 6365.
- `local const z_word_t FAR crc_braid_big_table[][256]` for the `N == 5`, `W == 8` branch, closing before the `W == 4` branch at line 7471.
- `local const z_crc_t FAR crc_braid_table[][256]` for the `N == 5`, `W == 4` branch at lines 7475-7683.
- `local const z_word_t FAR crc_braid_big_table[][256]` for the `N == 5`, `W == 4` branch at lines 7685-7893.
- `local const z_crc_t FAR crc_braid_table[][256]` for the `N == 6`, `W == 8` branch at lines 7903-8319.
- Start of `local const z_word_t FAR crc_braid_big_table[][256]` for the `N == 6`, `W == 8` branch at line 8321; this declaration continues beyond the chunk.

The table names intentionally repeat across mutually exclusive preprocessor branches. Only one branch for a selected `N` and `W` combination should survive preprocessing.

## Control Flow

There is no runtime control flow in this range. Selection is entirely compile-time:

- The outer header region is active only when `W` is defined, established before this chunk.
- `#if N == 3`, `#if N == 4`, `#if N == 5`, and `#if N == 6` select the braid width/table set.
- Nested `#if W == 8` and `#else /* W == 4 */` select 64-bit-word or 32-bit-word table layouts.
- `#endif` pairs close the selected `W` and `N` sections before the next `N` block begins.

The runtime CRC code outside this header depends on these precomputed tables for fast lookup-based CRC updates. This chunk only supplies constants.

## State And Invariants

All state in this chunk is immutable static data:

- Tables are declared `local const`, so they are internal/private to the including translation unit according to zlib's `local` macro.
- `FAR` is a storage/addressing qualifier macro inherited from zlib compatibility headers.
- `z_crc_t` entries are 32-bit CRC table values.
- `z_word_t` entries hold word-sized pre-shifted CRC values. In `W == 8` branches the constants are 64-bit-looking values with zero low-order bytes; in `W == 4` branches the `z_word_t` tables in this generated file use 32-bit-form constants.
- Every `[][256]` table row is expected to contain exactly 256 lookup entries. The number of rows varies with the generated braid configuration and is tied to `N` and `W`.

The main invariant is exact table integrity. These constants encode polynomial arithmetic for CRC-32 and are not self-validating in this header.

## Dependencies

This chunk depends on definitions outside the range:

- `local`, `FAR`, `z_crc_t`, and `z_word_t` are defined by zlib headers or surrounding source before this generated header is included.
- `N` and `W` are preprocessor configuration macros controlled by the including CRC implementation.
- The initial `#ifdef W` and earlier `#if N == 3` / `#if W == 8` scopes begin before line 4188.
- The code that indexes `crc_braid_table` and `crc_braid_big_table` lives outside this header, likely in `crc32.c`.
- The generator contract is documented by the file prologue: these tables are generated automatically by `crc32.c`.

## Risks And Edge Cases

- The chunk starts and ends inside active initializers. Editing or reviewing only this range can miss matching braces, declaration starts, and branch terminators.
- Table names are repeated by design. If preprocessor conditions are wrong or multiple `N` branches become active, duplicate internal definitions would occur.
- A single incorrect literal, missing comma, or wrong row length silently changes CRC results or breaks compilation.
- The generated header is large and branch-heavy; manual edits are high risk because values are algorithmically generated and hard to audit by inspection.
- The `W == 4` `z_word_t` tables use constants formatted as 32-bit values, while nearby `W == 8` branches use 64-bit-shifted constants. Consumers must match `W` and `z_word_t` width assumptions.
- Because these are `const` static tables, binary size can grow substantially for enabled braid configurations, though only one `N`/`W` branch should be compiled at a time.

## Unresolved Cross-Chunk References

- The start of the `N == 3`, `W == 8` `crc_braid_big_table` declaration is before this chunk, including its first rows and opening preprocessor context.
- The continuation and closing of the `N == 6`, `W == 8` `crc_braid_big_table` declaration is after this chunk.
- The surrounding header tail after this chunk includes later `W == 4` data for `N == 6`, final `#endif` closures, and `x2n_table`.
- Runtime consumers of `crc_braid_table`, `crc_braid_big_table`, and `x2n_table` are outside this file/range.
- The exact generation algorithm and validation expectations are in `crc32.c`, not visible in this chunk.


### chunk_e102b576ffe7_0003 lines 8372-9446

# Chunk Research: chunk_e102b576ffe7_0003

Source path: `sources/cmake/Utilities/cmzlib/crc32.h`
Line range: 8372-9446

## Scope

This chunk is entirely static CRC lookup data and preprocessor structure. It contains no callable functions, loops, branches at runtime, or mutable variables. The range starts in the middle of a `crc_braid_big_table` initializer for the `W == 8` configuration, crosses into the `W == 4` alternative table block, and ends after the complete `x2n_table` initializer.

## APIs and Data Definitions

- Continuation of `local const z_word_t FAR crc_braid_big_table[][256]` for the `W == 8` branch, visible from line 8372 through the table close at line 9009. The declaration itself is outside this chunk at line 8321, so this chunk contributes initializer rows rather than introducing the symbol.
- `local const z_crc_t FAR crc_braid_table[][256]` for the `W == 4` branch starts at line 9013 and closes at line 9221. Entries are 32-bit CRC constants arranged as rows of 256 values.
- `local const z_word_t FAR crc_braid_big_table[][256]` for the `W == 4` branch starts at line 9223 and closes at line 9431. Entries are word-sized constants used by the big-endian or word-oriented braid path.
- `local const z_crc_t FAR x2n_table[]` starts at line 9439 and closes at line 9446. It contains 32 precomputed CRC operator constants, likely for advancing CRC state by powers of two zero bits or bytes in combine-style operations.

These symbols are not public API in this header as written: `local` and `FAR` are macro-qualified storage/address annotations from zlib's portability layer. The externally visible behavior is indirect, through CRC routines that include this header and index these tables.

## Control Flow

- Runtime control flow is absent. All behavior is compile-time data selection and later table lookup by consumers outside this chunk.
- Line 9011 enters `#else /* W == 4 */`, ending the visible `W == 8` data branch and beginning the `W == 4` branch.
- Lines 9433, 9435, and 9437 close nested preprocessor regions opened before this chunk. The exact opening conditions are outside the line range, but the visible structure implies this generated header selects among word size and possibly architecture/endian/table-generation variants.
- `x2n_table` appears after those `#endif` directives, so it is not part of the immediately preceding `W == 8` or `W == 4` branch in this chunk.

## State and Invariants

- All state is immutable compile-time state:
  - Braid tables must preserve exact row order and exact 256-entry row width.
  - CRC constants must remain bit-exact; there is no runtime validation here.
  - `crc_braid_table` uses `z_crc_t`, while `crc_braid_big_table` uses `z_word_t`; consumers depend on those widths matching the selected `W` branch.
  - `x2n_table` contains 32 `z_crc_t` entries. Its order is semantically significant for exponent/power indexing by the CRC combine logic.
- The table names are reused across mutually exclusive preprocessor branches. This is safe only if exactly one branch contributes each symbol at compile time.

## Dependencies

- Macro/type dependencies visible in this chunk:
  - `W` selects 8-byte versus 4-byte word table layouts.
  - `local` controls linkage/storage duration.
  - `FAR` controls address-space qualification for portability.
  - `z_crc_t` is the CRC scalar type.
  - `z_word_t` is the word-sized table type.
- Consumers outside this chunk must know the implicit table dimensions and selected endianness/word-size interpretation.
- The constants depend on the CRC-32 polynomial and zlib's generated table-generation process. This chunk does not include the generator or derivation logic.

## Risks

- A single incorrect constant, missing comma, or shifted row changes CRC results while still compiling.
- Because the chunk begins mid-table, reviewing only this range cannot confirm the full `W == 8` table declaration, row count, or opening preprocessor condition.
- Because the chunk closes multiple preprocessor regions whose openings are outside the range, mismatched conditionals must be validated with neighboring chunks or full-file preprocessing.
- The repeated symbol names across branches rely on mutually exclusive preprocessor selection. If surrounding conditions change, duplicate definitions or missing definitions are possible.
- Portability depends on `z_word_t` width, endianness handling, and `W` being consistent with the consuming CRC implementation.

## Unresolved Cross-Chunk References

- The start of the `W == 8` `crc_braid_big_table` declaration is before this chunk at line 8321.
- The opening `#if` conditions closed by lines 9433, 9435, and 9437 are outside this chunk.
- The definitions of `local`, `FAR`, `z_crc_t`, `z_word_t`, and `W` are outside this chunk.
- Runtime use sites for `crc_braid_table`, `crc_braid_big_table`, and `x2n_table` are outside this header chunk, likely in CRC calculation and CRC-combine code.

