## `sources/mold/third-party/zlib/crc32.h`

**Purpose:** Partial view of zlib’s CRC-32 lookup-table header. This chunk is almost entirely precomputed constants used by optimized CRC calculation paths, including word-size-specific “braid” tables and a small exponentiation table for CRC combination math.

**Important symbols/configuration:**
- `crc_braid_table[][256]`: `local const z_crc_t FAR` lookup tables selected under `#else /* W == 4 */`, so this visible branch is for 32-bit word processing.
- `crc_braid_big_table[][256]`: `local const z_word_t FAR` lookup tables for the same `W == 4` branch, apparently arranged for an alternate byte/word ordering.
- Earlier in the chunk, before `#else /* W == 4 */`, there are large 64-bit-looking constants ending in `00000000`, indicating another conditional table variant is being closed out.
- `x2n_table[]`: 32-entry `z_crc_t` table of powers/operators used after the conditional table blocks. Constants include the CRC-32 reflected polynomial value `0xedb88320`.

**Dependencies:** This header depends on macros/types defined elsewhere: `local`, `FAR`, `z_crc_t`, `z_word_t`, and the conditional macro `W`. The surrounding preprocessor structure is only partially visible, with several closing `#endif`s before `x2n_table`.

**Integration role:** These constants are consumed by CRC-32 implementation code, likely to avoid runtime table generation and accelerate block processing. Because they are `local const`, they are intended as internal translation-unit data rather than exported ABI symbols.

**Risks:** The file is table-driven and generated-looking; manual edits are high risk because a single wrong constant silently corrupts CRC output. The `W == 4` selection and separate “big” table make portability sensitive to compile-time configuration, word size, and byte ordering assumptions. The large static tables also affect binary `.rodata` size and cache behavior.

**Study notes:** Treat this as data, not algorithm source. To understand behavior, look for the consuming CRC loop that indexes `crc_braid_table`, `crc_braid_big_table`, and `x2n_table`. For verification, compare known CRC-32 vectors and CRC-combine behavior rather than inspecting constants manually.
