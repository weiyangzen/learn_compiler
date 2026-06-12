# Chunk Research: chunk_1f0454ddee04_0002

Source path: `sources/gcc/zlib/crc32.h`
Line range: 4188-8371

## Scope

This chunk covers generated CRC-32 lookup-table data from `crc32.h`, which the file header says is generated automatically by `crc32.c`. The slice starts in the middle of a `crc_braid_big_table` initializer for the `N == 3`, `W == 8` case and ends in the middle of a `crc_braid_big_table` initializer for the `N == 6`, `W == 8` case. It also contains complete table blocks for the `N == 3` 32-bit word path, all `N == 4` paths, and all `N == 5` paths.

## APIs and Data Contracts

No callable API is defined in this chunk. Its externally relevant contract is a set of internal, compile-time-selected table definitions:

- `local const z_crc_t FAR crc_braid_table[][256]`
- `local const z_word_t FAR crc_braid_big_table[][256]`

The same identifiers appear repeatedly because each definition is guarded by mutually exclusive `#if N == ...` and `#if W == ...` conditions. Consumers see only the one table pair matching the compile-time braid count `N` and word width `W`.

`crc_braid_table` holds little-endian braid contribution tables using 32-bit CRC elements. `crc_braid_big_table` holds the big-endian counterpart using `z_word_t` elements, with 64-bit-looking hex literals in `W == 8` blocks and 32-bit literals in `W == 4` blocks.

## Control Flow

There is no runtime control flow in the chunk. The effective control flow is preprocessor selection:

- The chunk begins inside the `#if N == 3` / `#if W == 8` big-endian table.
- It includes the `#else /* W == 4 */` block for `N == 3`, defining both little-endian and big-endian braid tables for 32-bit words.
- It includes complete `#if N == 4` and `#if N == 5` specializations, each with `W == 8` and `W == 4` table alternatives.
- It begins the `#if N == 6` / `#if W == 8` specialization and reaches line 8371 before that table is complete.

At runtime, `crc32.c` uses the selected tables from `crc32.h` in braided CRC paths. The little-endian path indexes `crc_braid_table[k][byte]`; the big-endian path indexes `crc_braid_big_table[k][byte]`. The required row count is tied to `W`, and the selected block must match the compiled `W` value.

## State

The chunk contributes immutable static state only. All definitions are `local const ... FAR`, so the tables should have internal linkage or equivalent local visibility as defined by zlib's `local` macro, and they are not mutated after initialization.

Important state assumptions:

- Table dimensions are implicit in the initializer and must match the consumer loops over `k < W`.
- Table values are generated constants; manual edits risk silent CRC mismatches.
- Multiple same-named definitions are safe only because preprocessor guards make exactly one relevant definition visible.

## Dependencies

This chunk depends on definitions from surrounding zlib/GCC sources:

- `z_crc_t`, `z_word_t`, `FAR`, and `local` must be defined before including or compiling this header.
- Macros `N` and `W` determine which table specialization is compiled.
- `crc32.c` is the generation source and runtime consumer for these constants.
- Surrounding chunks provide the opening and closing table braces for partial tables, plus the base `crc_table`, `crc_big_table`, and trailing `x2n_table` definitions outside this range.

## Risks

- The chunk is not syntactically self-contained. It starts and ends inside array initializers, so validation must include adjacent chunks.
- Because the file is generated, source-of-truth changes should usually happen in `crc32.c` generation logic, not by editing literals here.
- Incorrect `N`/`W` guard structure can create duplicate symbol definitions or omit required tables.
- A single wrong literal, missing comma, or wrong row count can compile but produce incorrect CRC output for specific data sizes, endianness, and word widths.
- The big-endian tables are architecture-sensitive because `crc32.c` can select big-endian logic at runtime on systems whose endianness may not be fixed at compile time.

## Unresolved Cross-Chunk References

- Lines before 4188 contain the start of the active `N == 3`, `W == 8` `crc_braid_big_table` definition; this chunk only sees its tail.
- Lines after 8371 contain the rest of the `N == 6`, `W == 8` `crc_braid_big_table`, the `W == 4` alternative for `N == 6`, closing `#endif`s, and the final `x2n_table`.
- The exact generation algorithm for these literals is in `sources/gcc/zlib/crc32.c`, especially the `braid()` generator and table-writing code, outside this chunk.
- The runtime braided CRC loops that consume these tables are in `crc32.c`, outside this header chunk.
