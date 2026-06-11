# Research: sources/binutils-gdb/bfd/archive64.c

Source group: `group-000086-553b15fbc213`
Grouped report: `Docs/researches/groups/group-000086-553b15fbc213_research.md`

## `sources/binutils-gdb/bfd/archive64.c`
- Purpose: 64-bit archive symbol-map support, specifically Irix/MIPS-style `/SYM64/` armaps for archives whose member offsets exceed 32-bit range.
- Important symbols/configuration:
  - `_bfd_archive_64_bit_slurp_armap`: parses a 64-bit armap, reading 8-byte symbol count and 8-byte member offsets.
  - `_bfd_archive_64_bit_write_armap`: emits a `/SYM64/` symbol table with 8-byte offsets and 8-byte-aligned payload size.
  - Uses `bfd_getb64`/`bfd_putb64` and `BFD_ALIGN`; keyed off `BFD64` support in callers.
- Dependencies:
  - Shares archive structs/state with `archive.c` (`artdata`, `areltdata`, `carsym`, `ARFMAG`, `SARMAG`).
  - Uses generic BFD allocation/I/O/error routines.
- Integration role:
  - Acts as the overflow/fallback path when 32-bit archive map formats cannot encode member offsets.
  - `archive.c` dispatches here when it detects `/SYM64/` on input or when output offsets would exceed 32-bit limits.
- Risks:
  - Arithmetic is concentrated around `parsed_size`, `nsymz`, `ptrsize`, `stringsize`, and combined allocation size; the code explicitly defends against overflow and malformed sizes.
  - Behavior is specialized to one historical format; compatibility with other “64-bit archive” variants is intentionally narrow.
- Study notes:
  - This file is small because it only replaces armap encoding/decoding, not general member parsing.
  - Compare it directly with `do_slurp_coff_armap` and `_bfd_coff_write_armap`/`_bfd_bsd_write_armap` in `archive.c` to see the 32-bit vs 64-bit delta.
