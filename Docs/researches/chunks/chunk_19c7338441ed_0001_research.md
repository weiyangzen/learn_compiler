# Chunk Research: chunk_19c7338441ed_0001

Source path: `sources/newlib-cygwin/newlib/libc/iconv/ccs/cns11643_plane1.c`  
Line range: 1-4630

## Scope

This chunk is the first part of an automatically generated Newlib iconv CCS table source for `cns11643_plane1`. It contains:

- The file prologue and build guards for enabling this CCS only when `ICONV_TO_UCS_CCS_CNS11643_PLANE1` or `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` is defined.
- The complete `to_ucs_speed_cns11643_plane1[]` table for CNS11643 plane 1 code to UCS lookup, lines 18-2207.
- The complete `to_ucs_size_cns11643_plane1[]` table for the same direction in compact range form, lines 2209-3111.
- The beginning of `from_ucs_speed_cns11643_plane1[]`, lines 3113-4630, covering the heading block and data blocks through `Block 110, Array index 0x2D00`; the array continues in a later chunk.

## APIs And Data Exposed

The chunk defines three file-local `static const __uint16_t` arrays when their preprocessor conditions are true:

- `to_ucs_speed_cns11643_plane1[]`: enabled by `ICONV_TO_UCS_CCS_CNS11643_PLANE1` and no `TABLE_USE_SIZE_OPTIMIZATION`. It is a speed-optimized 16-bit lookup table declared as 33792 bytes.
- `to_ucs_size_cns11643_plane1[]`: enabled by `ICONV_TO_UCS_CCS_CNS11643_PLANE1` and `TABLE_USE_SIZE_OPTIMIZATION`. It is a size-optimized 16-bit lookup table declared as 12138 bytes.
- `from_ucs_speed_cns11643_plane1[]`: enabled by `ICONV_FROM_UCS_CCS_CNS11643_PLANE1` and no `TABLE_USE_SIZE_OPTIMIZATION`. This chunk only includes the first part of the 50176-byte array.

No callable functions are defined in this range. The public descriptor `_iconv_ccs_cns11643_plane1` is not in this chunk; later lines bind one of these arrays into `iconv_ccs_t`.

## Control Flow

All control flow in this range is compile-time selection:

- The whole file body is excluded unless at least one CNS11643 plane 1 conversion direction is enabled.
- `ccsbi.h` defines the plane 1 macros from EUC-TW build macros: `_ICONV_FROM_ENCODING_EUC_TW` enables the `TO_UCS` table, and `_ICONV_TO_ENCODING_EUC_TW` enables the `FROM_UCS` table.
- `ccs.h` defines `TABLE_USE_SIZE_OPTIMIZATION` when `PREFER_SIZE_OVER_SPEED` or `__OPTIMIZE_SIZE__` is set, selecting the compact tables instead of the speed tables.

Runtime lookup is handled outside this file by the generic table CES implementation. For speed tables, `find_code_speed()` uses the high byte of a 16-bit input as an index into the heading block, treats `INVBLK` as a missing high-byte block, and otherwise adds the low byte to the returned block offset. For size tables, `find_code_size()` binary-searches the range list and indexes into the range payload.

## Table Layout And State

The speed table layout in this chunk is state encoded as constants:

- The first 256 entries are the heading block.
- Each heading entry is either `INVBLK` or an offset such as `0x0100`, `0x0200`, etc.
- Each referenced block is 256 entries and contains either a mapped 16-bit value or `INVALC`.
- `to_ucs_speed_cns11643_plane1[]` maps CNS11643 plane 1 byte pairs to UCS code points. Its populated high-byte blocks are annotated as CNS blocks 34-39 and 67-126.
- `from_ucs_speed_cns11643_plane1[]` maps UCS code points to CNS11643 plane 1 byte pairs. Within this chunk, it starts at UCS high-byte heading coverage and reaches block 110 at offset `0x2D00`; later blocks are outside this line range.

The size table layout is also fully contained in this chunk:

- Header values are `0x0042` ranges, `0x0000` unranged codes, and first unranged-code index `0x17B5`.
- The range list begins at array index `0x0003`.
- The table declares ranges from `0x2121-0x2139`, `0x213E-0x217E`, and then dense CNS code ranges through `0x7D21-0x7D4B`.
- The final comment says `Unranged codes (66 codes)`, but the header says zero unranged codes. This appears to be a generator/comment inconsistency visible in the chunk; consumers follow the numeric header, not the comment.

There is no mutable state in this chunk. All arrays are `static const`, so runtime state is limited to external descriptors and converter instances that hold pointers to these tables.

## Dependencies

Direct includes in this chunk:

- `ccsbi.h`: generated enablement and forward declarations for built-in CCS tables.
- `_ansi.h`, `sys/types.h`, `sys/param.h`: Newlib/platform typedef and byte-order support.
- `ccs.h`: defines `iconv_ccs_t`, `TABLE_16BIT`, optimization constants, and marker values `INVALC`/`INVBLK`.
- `ccsnames.h`: provides `ICONV_CCS_CNS11643_PLANE1`, used later in the descriptor outside this chunk.

Important external consumers and integrations:

- `sources/newlib-cygwin/newlib/libc/iconv/ces/table.c` performs table lookup using the layouts defined here.
- `sources/newlib-cygwin/newlib/libc/iconv/ccs/ccsbi.c` registers `_iconv_ccs_cns11643_plane1` in `_iconv_ccs[]` when enabled.
- `sources/newlib-cygwin/newlib/libc/iconv/ces/euc.c` names `cns11643_plane1` as EUC-TW plane 1 with no prefix, two bytes, and MSB handling enabled.
- `cns11643_plane2.c` and `cns11643_plane14.c` are sibling plane tables used by EUC-TW but are not defined here.

## Risks And Edge Cases

- Generated data must stay aligned with the generic table ABI. A single missing, inserted, or shifted `__uint16_t` value can corrupt all later lookups because offsets are positional.
- `INVALC` and `INVBLK` are both `0xFFFF`; correctness depends on lookup context distinguishing invalid blocks from invalid code entries.
- The speed table heading and block offsets assume 256-entry blocks. Any consumer that changes `find_code_speed()` semantics would break these generated tables.
- The size table has a suspicious `Unranged codes (66 codes)` comment despite a zero unranged-count header. This is probably harmless for current code because the header controls lookup, but it is a useful regeneration-check signal.
- Only 16-bit UCS values are representable through these tables. The generic converter rejects `from UCS` inputs above `0xFFFF`.
- The chunk ends in the middle of `from_ucs_speed_cns11643_plane1[]`; line 4630 is not a standalone compilation unit boundary.
- The file header says it is generated and should not be hand-edited. Behavioral fixes should target the generator/source mapping data rather than patching individual literals.

## Unresolved Cross-Chunk References

- The remainder and closing brace of `from_ucs_speed_cns11643_plane1[]` are in later chunks.
- The complete `from_ucs_size_cns11643_plane1[]` table is in later chunks.
- The public `_iconv_ccs_cns11643_plane1` descriptor that publishes the selected table pointers is in later chunks.
- End-of-file preprocessor closure for the top-level CNS11643 plane 1 guard is outside this chunk.
- Any whole-file assessment of bidirectional mapping consistency requires comparing this chunk's complete `to_ucs_*` tables with the later complete `from_ucs_*` tables.
