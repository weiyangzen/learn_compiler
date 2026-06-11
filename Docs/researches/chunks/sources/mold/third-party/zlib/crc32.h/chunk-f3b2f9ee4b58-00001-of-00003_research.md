## `sources/mold/third-party/zlib/crc32.h`

**Purpose:** Generated lookup-table header for fast CRC-32 calculation in zlib. The visible chunk is almost entirely static constant table data produced by `crc32.c`, not hand-written logic.

**Important symbols/configuration:**
- `crc_table[]`: base 256-entry CRC lookup table using `z_crc_t`.
- `crc_big_table[]`: byte-order/word-oriented table selected when `W` is defined.
- `crc_braid_table[][256]`: braid/parallel CRC tables selected by `N`.
- `crc_braid_big_table[][256]`: big-endian or word-oriented braid companion tables.
- Preprocessor controls:
  - `#ifdef W`
  - `#if W == 8` vs `#else /* W == 4 */`
  - `#if N == 1`, `#if N == 2`, `#if N == 3`
- Uses `local`, `FAR`, `z_crc_t`, and `z_word_t`, all defined outside this chunk.

**Dependencies:** This header depends on zlib’s internal type and storage macros. It has no visible includes or functions. It is intended to be included from code that already defines the CRC configuration macros and zlib internal types.

**Integration role:** Provides precomputed constants so CRC update code can avoid recomputing polynomial reductions at runtime. The `W` and `N` switches let the same generated header support different word sizes and braid widths.

**Risks:**
- Generated data is large and fragile; manual edits risk silent checksum corruption.
- Correctness depends on `W`, `N`, `z_crc_t`, and `z_word_t` matching the consuming CRC implementation.
- The chunk ends mid-table, so this is only a partial view; final declarations and later `N` configurations are not visible here.
- Duplicate-looking tables are intentional variants for width/endian/braid settings, not obvious redundancy.

**Study notes:** Treat this as binary-tooling-relevant constant data. For behavior, study the generator `crc32.c` and the consuming CRC implementation rather than trying to reason from individual constants. The key review concern is configuration consistency, not algorithmic control flow inside this header.
