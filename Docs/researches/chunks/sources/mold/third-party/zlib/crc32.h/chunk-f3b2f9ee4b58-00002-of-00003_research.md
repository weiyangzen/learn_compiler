## `sources/mold/third-party/zlib/crc32.h`

Partial view of an internal zlib CRC header containing generated/precomputed lookup tables for braided CRC-32 calculation variants. The visible code is almost entirely constant data, selected by preprocessor configuration.

Important symbols/configuration:
- `crc_braid_table[][256]`: `local const z_crc_t FAR` table of 256-entry CRC lookup rows.
- `crc_braid_big_table[][256]`: `local const z_word_t FAR` table, apparently the word-sized/big-endian companion table for the same braid configuration.
- Compile-time selectors:
  - `#if N == 4`, `#if N == 5`, `#if N == 6`
  - `#if W == 8` / `#else /* W == 4 */`
- Types/macros used but not defined in this chunk: `local`, `FAR`, `z_crc_t`, `z_word_t`, `N`, `W`.

Dependencies and integration role:
- This header depends on surrounding zlib CRC configuration defining the word width `W`, braid count `N`, storage qualifiers, and CRC integer types.
- The repeated symbol names are safe only because the preprocessor selects one mutually exclusive block for a given `N`/`W` combination.
- These tables are intended to be consumed by CRC implementation code that indexes by byte values; the chunk itself contains no functions or control flow.

Risks:
- Table correctness is critical: a single corrupted constant silently changes CRC results.
- Type width matters. Some `W == 8` tables use 64-bit-looking constants with high-order CRC values and zero low bits, so `z_word_t` must match expectations.
- Compile-time configuration must define exactly one supported `N`/`W` path; otherwise symbols may be missing or duplicated.
- Large constant tables increase `.rodata` size and can affect embedded/static builds.

Study notes:
- Treat this as generated data, not hand-authored algorithm logic.
- Review nearby code for how `N` and `W` are chosen before modifying.
- If validating changes, compare CRC outputs against known vectors rather than visually auditing table values.
