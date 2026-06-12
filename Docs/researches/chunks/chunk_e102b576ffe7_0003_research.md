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
