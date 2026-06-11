# Research: sources/bpf-next/lib/lz4/lz4defs.h

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lz4/lz4defs.h`
Purpose: shared LZ4 kernel header defining architecture-aware primitives, constants, enums, and low-level helpers used by both compression and decompression.

Important symbols/configuration:
- Architecture/endianness switches: `LZ4_ARCH64`, `LZ4_LITTLE_ENDIAN`.
- Format constants: `MINMATCH`, `WILDCOPYLENGTH`, `LASTLITERALS`, `MFLIMIT`, `MATCH_SAFEGUARD_DISTANCE`, `ML_BITS`, `RUN_MASK`, `ML_MASK`.
- Memory helpers: `LZ4_read*`, `LZ4_write*`, `LZ4_copy8`, `LZ4_wildCopy`, `LZ4_count`.
- API control enums: `limitedOutput_directive`, `tableType_t`, `dict_directive`, `dictIssue_directive`, `endCondition_directive`, `earlyEnd_directive`.

Dependencies:
- Pulls in `linux/lz4.h` for public types/constants such as `LZ4_DISTANCE_MAX`, stream structs, and bounds macros.
- Uses kernel unaligned access, string ops, bitops, and types.

Integration role:
- Central ABI/implementation glue for the kernel LZ4 port. All source files depend on these definitions being consistent with `linux/lz4.h`.

Risks:
- `LZ4_wildCopy()` intentionally over-writes up to 7 bytes past `dstEnd`; callers must preserve the required guard space.
- `LZ4_count()` and `LZ4_NbCommonBytes()` rely on arch-specific word reads and bit-scan behavior.
- Any mismatch between these constants and external LZ4 format assumptions would break interoperability.

Study notes:
- This file is the best place to learn the encoding invariants before reading the larger state machines.
- The enums explain why the core functions are heavily parameterized instead of duplicated.
