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
