# Chunk Research: chunk_9fdccb58a266_0001

Source path: `sources/nasm/zlib/crc32.h`
Line range: 1-4187

## Scope

This chunk is the opening 4,187-line slice of zlib's generated CRC-32 table header. The file comment says it is generated automatically by `crc32.c`; it is included by `sources/nasm/zlib/crc32.c` only in the static-table build, when `DYNAMIC_CRC_TABLE` is not defined.

The chunk contains immutable C table initializers and preprocessor selection logic. It has no functions, loops, assignments, or runtime control flow of its own. The visible data covers:

- The base reflected CRC-32 byte table `crc_table`.
- The endian-swapped word table `crc_big_table` for `W == 8` and `W == 4`.
- Complete braid tables for `N == 1` and `N == 2`, each with `W == 8` and `W == 4` variants.
- The beginning of the `N == 3`, `W == 8` braid tables.

The requested range ends in the middle of the `N == 3`, `W == 8` `crc_braid_big_table` initializer. The closing braces, remaining rows, `W == 4` alternative for `N == 3`, later `N == 4..6` tables, the closing `#endif` for `#ifdef W`, and `x2n_table` are outside this chunk.

## APIs And Data Defined

The exported surface is a set of `local const` arrays whose names are consumed directly by `crc32.c`:

- `local const z_crc_t FAR crc_table[]` at lines 5-57: 256 entries for byte-at-a-time reflected CRC-32 updates.
- `local const z_word_t FAR crc_big_table[]` under `#ifdef W`: a 256-entry byte-swapped table for big-endian word processing. Lines 63-149 define the 64-bit `W == 8` representation, and lines 153-205 define the 32-bit `W == 4` representation.
- `local const z_crc_t FAR crc_braid_table[][256]`: little-endian braid tables selected by `N` and `W`. In this chunk, complete variants are visible for `N == 1`, `N == 2`, and the `N == 3`, `W == 8` branch.
- `local const z_word_t FAR crc_braid_big_table[][256]`: big-endian braid tables selected by `N` and `W`. Complete variants are visible for `N == 1` and `N == 2`; the `N == 3`, `W == 8` variant starts at line 3707 and is incomplete at the chunk boundary.

The arrays are generated for the CRC polynomial used by `crc32.c` (`POLY 0xedb88320`). They are not a standalone public API like `get_crc_table()`, but they form the static backing data for the exported zlib CRC functions when dynamic table construction is disabled.

## Control Flow

There is no runtime control flow in this header. The only control flow is compile-time selection:

1. `crc_table` is always declared in this generated header.
2. `#ifdef W` gates all word and braid tables. If `crc32.c` does not define `W`, only the base byte table and later `x2n_table` are relevant.
3. `#if W == 8` selects 64-bit `z_word_t` tables; the `#else /* W == 4 */` branches select 32-bit tables.
4. Separate `#if N == 1`, `#if N == 2`, and `#if N == 3` blocks expose exactly one braid-table set for the configured braid count.

The runtime CRC path in `crc32.c` uses this data as follows:

- Byte-prefix and tail processing indexes `crc_table[(crc ^ byte) & 0xff]`.
- Big-endian word processing uses `crc_big_table`.
- Braided processing in `crc32_z()` indexes `crc_braid_table[k][byte]` for little-endian words and `crc_braid_big_table[k][byte]` for big-endian words, with `k` ranging over the selected word width.
- `crc_word()` and `crc_word_big()` combine braid results using the base and big-endian tables.

## State And Data Model

All state in this chunk is immutable compile-time data. There are no mutable globals here; the dynamic-table build in `crc32.c` declares mutable arrays with the same names and fills them through `make_crc_table()`.

The data model is table-driven CRC arithmetic:

- `crc_table` maps one byte plus the low CRC byte to the next reflected CRC state.
- `crc_big_table` stores the byte-swapped form needed when processing the most-significant byte first in big-endian word paths.
- `crc_braid_table` and `crc_braid_big_table` store precomputed CRC effects for interleaved "braids" of machine words. `N` is the number of parallel braids, and `W` is the bytes per word.
- For `W == 8`, each selected braid table has eight 256-entry rows. For `W == 4`, each selected braid table has four 256-entry rows.

Because `crc32.c` sets the default `N` to 5 and chooses `W` from platform/configuration, much of this chunk is conditional data that compiles out for any one build. The generated header intentionally carries many `N` and `W` combinations so a single checked-in header supports static tables for multiple configurations.

## Dependencies

This chunk depends on definitions supplied by the includer, not by this header:

- `local`, `FAR`, `z_crc_t`, `Z_U4`, `Z_U8`, and related zlib types/macros come from `zutil.h` and `zconf.h` before `crc32.c` includes `crc32.h`.
- `z_word_t`, `W`, and `N` are established in `crc32.c` before the include. `W` is normally 8 on `__x86_64__` and `__aarch64__`, otherwise 4 when a 32-bit type is available; `N` defaults to 5 unless `Z_TESTN` overrides it.
- The table contents are generated by `make_crc_table()` and `braid()` in `crc32.c` when compiled with `MAKECRCH`.
- Runtime consumers are the static-table branches of `crc32_z()`, `crc_word()`, `crc_word_big()`, `crc32_combine*()`, and `get_crc_table()` in `crc32.c`.

The header is not independently compilable: it assumes the includer has already chosen valid `N` and `W` values and provided all storage-class/type macros.

## Risks And Review Notes

- This is generated arithmetic data. Manual edits are high risk because a single wrong constant can silently corrupt CRC results while still compiling cleanly.
- The line range ends inside an initializer. Any analysis or tooling that treats this chunk as standalone C will see unbalanced braces and preprocessor conditionals.
- `N`/`W` branch structure must stay synchronized with `crc32.c`. `crc32.c` allows `N` in 1..6 and `W` in 4 or 8; static builds need matching table blocks for every supported combination.
- The default runtime configuration (`N == 5`) is not covered by this chunk. This chunk still matters for test builds or platform overrides that select `N == 1`, `N == 2`, or partially visible `N == 3`.
- `crc_big_table` and `crc_braid_big_table` encode byte order assumptions used by big-endian paths. Replacing them with little-endian rows, changing literal widths, or truncating 64-bit entries would break big-endian CRC calculation.
- Static and dynamic builds must remain numerically identical. If `crc32.c`'s generator logic changes, this generated header must be regenerated rather than patched by hand.

## Unresolved Cross-Chunk References

- Lines after 4187 complete the `N == 3`, `W == 8` `crc_braid_big_table` row that starts at line 4138, then add the remaining rows of that table.
- Later chunks provide the `N == 3`, `W == 4` branch, all `N == 4`, `N == 5`, and `N == 6` branches, the close of the outer `#ifdef W`, and `x2n_table`.
- `x2n_table`, outside this chunk, is required by CRC combine operations and is generated by the same `make_crc_table()` path.
- The generator and runtime semantics are in `sources/nasm/zlib/crc32.c`; this header only contains generated constants, so any behavioral change must be evaluated against that source.
