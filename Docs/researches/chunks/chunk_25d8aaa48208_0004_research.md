# Chunk Research: chunk_25d8aaa48208_0004

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/ksx1001.c`
Line range: 15322-15612

## Scope

This chunk is the final slice of the generated iconv CCS table file for the `ksx1001` encoding. It has two distinct parts:

- Lines 15322-15571 finish the `from_ucs_size_ksx1001[]` static size-optimized UCS-to-KSX1001 mapping table.
- Lines 15575-15611 define the exported `_iconv_ccs_ksx1001` descriptor that registers the built-in table pointers and optimization modes with the iconv table converter.

The chunk contains no hand-written conversion algorithm. Its behavior comes from generated data layout plus compile-time selection of which tables are present.

## APIs And Data Defined

The chunk completes the local static object:

- `from_ucs_size_ksx1001[]`: a `static const __uint16_t` array enabled only when `ICONV_FROM_UCS_CCS_KSX1001` and `TABLE_USE_SIZE_OPTIMIZATION` are both defined. Earlier lines define its header and range metadata; this chunk contains the tail of the unranged `(UCS, KSX1001)` pairs and closes the array.

The visible mapping pairs are all Hangul syllable Unicode code points from `0xD25C` through `0xD79D`, mapped to KSX1001 two-byte codes from `0x457E` through `0x487E`, with gaps in both domains. The KSX1001 codes stay in valid 94x94-style byte ranges visible as rows such as `0x46xx`, `0x47xx`, and `0x48xx`, with low bytes constrained to printable row-cell values like `0x21-0x7E`.

The chunk also defines the public built-in CCS descriptor:

- `_iconv_ccs_ksx1001`: a `const iconv_ccs_t` with `TABLE_VERSION_1`, name `ICONV_CCS_KSX1001`, and `TABLE_16BIT`.

The descriptor's `from_ucs_type/from_ucs` fields are selected by preprocessor conditionals:

- If `ICONV_FROM_UCS_CCS_KSX1001` and `TABLE_USE_SIZE_OPTIMIZATION` are defined, it advertises `TABLE_SIZE_OPTIMIZED` and points at `from_ucs_size_ksx1001`.
- If `ICONV_FROM_UCS_CCS_KSX1001` is defined without `TABLE_USE_SIZE_OPTIMIZATION`, it advertises `TABLE_SPEED_OPTIMIZED` and points at `from_ucs_speed_ksx1001`.
- If UCS-to-KSX1001 conversion is not built in, it advertises `TABLE_SPEED_OPTIMIZED` with a `NULL` table pointer.

The descriptor's `to_ucs_type/to_ucs` fields follow the same pattern for KSX1001-to-UCS conversion:

- `ICONV_TO_UCS_CCS_KSX1001` plus `TABLE_USE_SIZE_OPTIMIZATION` selects `TABLE_SIZE_OPTIMIZED` and `to_ucs_size_ksx1001`.
- `ICONV_TO_UCS_CCS_KSX1001` without size optimization selects `TABLE_SPEED_OPTIMIZED` and `to_ucs_speed_ksx1001`.
- If KSX1001-to-UCS conversion is not built in, the table pointer is `NULL`.

## Control Flow

There is no runtime control flow inside the mapping data itself. The data is consumed by generic iconv table routines outside this file.

Compile-time control flow is significant:

1. The closing `#endif` at line 15573 ends the size-optimized UCS-to-KSX1001 table block.
2. `_iconv_ccs_ksx1001` is always emitted when the outer file guard has enabled at least one KSX1001 conversion direction.
3. Preprocessor branches inside the initializer choose whether each direction uses a size-optimized table, a speed-optimized table, or no table.

At runtime, table initialization code searches built-in `iconv_ccs_t` descriptors by `name`. If the selected direction's table pointer is `NULL`, initialization for that direction fails. Otherwise, the generic converter copies the descriptor's `bits`, optimization type, and table pointer into an iconv CCS descriptor and dispatches to `find_code_size` or `find_code_speed` according to the advertised optimization.

## State And Data Effects

The chunk defines immutable static/generated data and one immutable exported descriptor. It does not allocate memory, mutate global state, perform I/O, or update conversion state directly.

Its indirect state effect is on iconv conversion behavior:

- The final `from_ucs_size_ksx1001` pairs determine whether selected Korean Hangul syllables in the `0xD25C-0xD79D` range can be encoded to KSX1001.
- `_iconv_ccs_ksx1001` determines which table representation the generic iconv table code will use for each conversion direction.
- A `NULL` pointer in either direction marks that direction unavailable even though the descriptor itself may still be registered because the opposite direction was compiled in.

The table data is `const`; consumers must treat it as read-only. The initializer casts static table addresses to `(__uint16_t *)`, dropping `const` at the expression level even though the `iconv_ccs_t` fields are `const __uint16_t *`.

## Dependencies

Visible dependencies in and around this chunk:

- `ccsbi.h` provides the built-in CCS registry declarations and exposes `_iconv_ccs_ksx1001` when the relevant feature macros are enabled.
- `_ansi.h`, `sys/types.h`, and `sys/param.h` provide platform type and endian support used by the iconv CCS infrastructure.
- `ccs.h` defines `iconv_ccs_t`, `TABLE_VERSION_1`, `TABLE_16BIT`, `TABLE_SIZE_OPTIMIZED`, `TABLE_SPEED_OPTIMIZED`, and the size-optimized table layout constants.
- `ccsnames.h` defines `ICONV_CCS_KSX1001` as the CCS name string.
- `from_ucs_speed_ksx1001`, `to_ucs_size_ksx1001`, and `to_ucs_speed_ksx1001` are defined in earlier conditional sections of the same source file and are referenced by the descriptor when their matching build macros are active.
- Generic table conversion code in `newlib/libc/iconv/ces/table.c` interprets the descriptor and calls `find_code_size` or `find_code_speed` for 16-bit conversions.

## Risks And Invariants

- The chunk begins mid-array. The visible `from_ucs_size_ksx1001` pairs depend on header counts and range metadata defined before this chunk: `0x01B6` ranges, `0x1338` unranged codes, and first unranged pair index `0x1424`.
- The repeated comments in this tail all say `Array index: 0x1424`; they identify the start of the unranged-pair area rather than each pair's actual index. A reader should not treat them as per-line offsets.
- The size-optimized table format relies on sorted searchable data. The visible UCS keys are monotonically increasing; disrupting ordering would risk failed binary/range lookup in `find_code_size`.
- Each mapping entry is stored as two 16-bit values. Any insertion or deletion must preserve pair alignment and the earlier header counts, or every later lookup can be displaced.
- KSX1001 output values are represented as packed two-byte codes. Values must stay within the encoding's valid lead/trail byte space expected by table converters and EUC-style callers.
- The descriptor initializer and `iconv_ccs_t` field order must remain synchronized. A field-order change in `ccs.h` would silently reinterpret optimization tags as pointers or vice versa.
- The comments for the `to_ucs_size_ksx1001` descriptor branch label it as a "speed-optimized table" even though the code selects `TABLE_SIZE_OPTIMIZED` and `to_ucs_size_ksx1001`; this appears to be a generated comment mismatch, not a behavior mismatch.
- The casts to `(__uint16_t *)` unnecessarily remove `const` from table addresses before assignment to `const __uint16_t *`. This is not a runtime bug here, but it weakens compile-time const checking if the initializer pattern is copied elsewhere.
- When a conversion direction is disabled, the descriptor still uses `TABLE_SPEED_OPTIMIZED` with `NULL`. Generic initialization must check the pointer before using the optimization tag, and `table.c` does so for built-in descriptors.

## Unresolved Cross-Chunk References

- The declaration, header, range list, and most mapping pairs for `from_ucs_size_ksx1001[]` are before line 15322.
- The preceding chunk contains the start of this final Hangul mapping run, including mappings before Unicode `0xD25C` and KSX1001 code `0x457E`.
- The speed-optimized UCS-to-KSX1001 table and both KSX1001-to-UCS table variants are defined earlier in the file under separate preprocessor guards.
- The outer file-level guard begins near the top of the file and is only closed by the final `#endif` visible at line 15611.
- Lookup semantics for `TABLE_SIZE_OPTIMIZED` and `TABLE_SPEED_OPTIMIZED` live in generic iconv table code, not in this chunk.
- Higher-level encoding selection and registration of `_iconv_ccs_ksx1001` in the built-in CCS array are outside this file slice.
