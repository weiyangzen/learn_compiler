# Chunk Research: chunk_20df19b8e31b_0002

Source: `sources/newlib-cygwin/newlib/libc/iconv/ccs/ksx1001.c`
Line range: 4643-9236

## Scope

This chunk covers the middle-to-end portion of the generated KS X 1001 UCS-to-CCS conversion tables. It is split across two compile-time variants:

- Lines 4643-9091 continue and finish `from_ucs_speed_ksx1001[]`, the speed-optimized 16-bit UCS -> KS X 1001 table declared before this chunk at line 4270.
- Lines 9092-9236 close the speed table guard and start `from_ucs_size_ksx1001[]`, the size-optimized 16-bit UCS -> KS X 1001 table declared at line 9103. This chunk includes the size-table header and range-list entries through array index `0x0180`.

The file is generated table data. There are no function definitions, loops, branches, assignments, or mutable globals inside the requested range beyond static constant array initializers and preprocessor structure.

## APIs And Exposed Symbols

The chunk contributes data for these internal static arrays:

- `from_ucs_speed_ksx1001[]`: `static const __uint16_t` table enabled when `ICONV_FROM_UCS_CCS_KSX1001` is defined and `TABLE_USE_SIZE_OPTIMIZATION` is not defined.
- `from_ucs_size_ksx1001[]`: `static const __uint16_t` table enabled when both `ICONV_FROM_UCS_CCS_KSX1001` and `TABLE_USE_SIZE_OPTIMIZATION` are defined.

Neither array is directly exported because both are `static`. The public file-level export outside this chunk is `_iconv_ccs_ksx1001`, an `iconv_ccs_t` descriptor near the end of the file. Depending on the same compile-time flags, that descriptor stores a pointer to either `from_ucs_speed_ksx1001` or `from_ucs_size_ksx1001` in its `from_ucs` field and tags it with `TABLE_SPEED_OPTIMIZED` or `TABLE_SIZE_OPTIMIZED`.

The table becomes reachable through the generated built-in CCS registry `_iconv_ccs[]` in `sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsbi.c` when KS X 1001 conversion is enabled. The corresponding extern declaration is generated in `ccsbi.h`.

## Data Layout

### Speed-Optimized Region

The speed table uses a 256-entry heading block before this chunk. Runtime lookup treats the high byte of the UCS code as a heading-block index:

```c
idx = tblp[code >> 8];
if (idx == INVBLK) return INVALC;
return tblp[(code & 0x00FF) + idx];
```

Within this chunk, table comments identify populated 256-entry low-byte blocks. Each block maps `UCS & 0x00FF` to a KS X 1001 two-byte code or to `INVALC`.

Visible speed-table blocks in this chunk:

- Continues the tail of Block 38 (`Array index 0x0B00`) from before the requested range.
- Blocks 39, 49-52, 79-160, 173-216, 250-251, and 256, with array indices from `0x0C00` through `0x9100`.
- Blocks are sparse in Unicode high-byte space. The jumps from 52 to 79, 160 to 173, and 216 to 250 are expected because high-byte regions with no mappings are represented in the heading block by `INVBLK` rather than by physical data blocks.

The values are 16-bit KS X 1001 code positions such as `0x2121`, `0x4A61`, `0x7D55`, and so on. `INVALC` is the invalid code marker `0xFFFF` from `ccs.h`.

The chunk ends the speed table with:

- Block 250 at array index `0x8F00`.
- Block 251 at array index `0x9000`.
- Block 256 at array index `0x9100`.
- The array closing brace and guard close at lines 9091-9092.

### Size-Optimized Region

The size table begins at line 9103 and uses a compact format consumed by `find_code_size()` in `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c`.

The first three entries visible in this chunk are:

- `0x01B6`: ranges count, read via `RANGES_NUM_INDEX`.
- `0x1338`: unranged code count, read via `UNRANGED_NUM_INDEX`.
- `0x1424`: first unranged pair index, read via `FIRST_UNRANGED_INDEX_INDEX`.

After that, range descriptors begin at `FIRST_RANGE_INDEX`. Each range descriptor is three `__uint16_t` values:

- first UCS code in range,
- last UCS code in range,
- array index where the output values for that range start.

This chunk includes the beginning of the range list from:

- `0x00B0..0x00BF -> 0x0525`
- through `0x63A0..0x63A2 -> 0x0AC9`

The range list continues after line 9236. The chunk does not include the range payload arrays, the complete range descriptor list, or the unranged pairs section.

## Control Flow

There is no runtime control flow in this chunk. The relevant control flow is in consumers:

- `table_init_from_ucs()` searches `_iconv_ccs[]` for the encoding name, allocates an `iconv_ccs_desc_t`, copies the selected built-in table pointer and optimization type, then returns the descriptor.
- `table_convert_from_ucs()` rejects UCS inputs above `0xFFFF` and the `INVALC` sentinel, then selects lookup strategy by `ccsp->optimization`.
- `find_code_speed()` uses the high-byte heading block plus low-byte offset to do O(1) lookup.
- `find_code_size()` binary-searches the range descriptors first, then binary-searches the unranged pairs if no range matches.

For KS X 1001 output, successful lookup returns a 16-bit code. `table_convert_from_ucs()` writes it in big-endian byte order to the output buffer because table-based 16-bit encodings are treated as big-endian in `ces/table.c`.

## State And Mutability

All table data in this chunk is static, constant, and process-global. There is no mutable state inside the chunk.

Runtime state is held by `iconv_ccs_desc_t` instances allocated by `table_init_from_ucs()`. Those descriptors point back to the immutable table data and store:

- `bits = TABLE_16BIT`
- `type = TABLE_BUILTIN`
- `optimization = TABLE_SPEED_OPTIMIZED` or `TABLE_SIZE_OPTIMIZED`
- `tbl = from_ucs_speed_ksx1001` or `from_ucs_size_ksx1001`

The table memory itself is not freed by `table_close()` for built-in tables.

## Dependencies

This chunk depends on definitions and compile-time guards from outside the requested range:

- `ccs.h` defines `INVALC`, `INVBLK`, `TABLE_16BIT`, `TABLE_SPEED_OPTIMIZED`, `TABLE_SIZE_OPTIMIZED`, and the `iconv_ccs_t` / `iconv_ccs_desc_t` structures.
- `ccs.h` also defines `TABLE_USE_SIZE_OPTIMIZATION` when `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__` is set.
- `ccsbi.h` maps enabled encodings to `ICONV_FROM_UCS_CCS_KSX1001` / `ICONV_TO_UCS_CCS_KSX1001` and declares `_iconv_ccs_ksx1001`.
- `ksx1001.c` lines before this chunk declare the start of `from_ucs_speed_ksx1001[]` and its heading block.
- `ksx1001.c` lines after this chunk complete `from_ucs_size_ksx1001[]` and define `_iconv_ccs_ksx1001`.
- `ces/table.c` implements the generic table lookup and conversion routines that interpret the layout.

## Risks And Edge Cases

- The speed-table data must stay consistent with its heading block outside this chunk. A wrong heading-block offset would index the wrong 256-entry block or land on `INVALC`-heavy data.
- The physical speed blocks are sparse and non-contiguous by Unicode high-byte number. Any tool that assumes comments increase by one semantic block per 256-entry physical block would misread the layout.
- `INVALC` is `0xFFFF`; valid KS X 1001 output values must not collide with it. The visible output values are two-byte KS X 1001 codes below `0xFFFF`.
- The requested range crosses a preprocessor boundary. A chunk-level reader must not treat both `from_ucs_speed_ksx1001[]` and `from_ucs_size_ksx1001[]` as compiled simultaneously under the same optimization configuration.
- The size table in this chunk is incomplete. The header says range payloads begin at indices such as `0x0525`; those payload indices and the first unranged index `0x1424` are outside this chunk's visible data. Validation of range target correctness requires later lines.
- The size-table binary search assumes sorted, non-overlapping range descriptors and sorted unranged pairs. This chunk shows ascending range starts, but full correctness depends on the continuation after line 9236.
- The generated file warning says not to edit the file manually. Manual changes to table data could silently produce wrong conversions without compile-time type errors.

## Unresolved Cross-Chunk References

- The start of `from_ucs_speed_ksx1001[]`, including the heading block and Blocks before line 4643, is outside this chunk. That earlier region determines which UCS high bytes can reach the blocks visible here.
- The tail of Block 38 begins before line 4643, so this chunk only partially observes that block.
- The full `from_ucs_size_ksx1001[]` table continues after line 9236. The rest of the range list, range payload values, and unranged code/value pairs must be read from later chunks.
- `_iconv_ccs_ksx1001` is defined after this chunk. This report infers the exposure path from nearby file context, but the descriptor body itself is outside the requested range.
- The KS X 1001 encoding name macro value `ICONV_CCS_KSX1001` is defined in `ccsnames.h`, not in this chunk.
