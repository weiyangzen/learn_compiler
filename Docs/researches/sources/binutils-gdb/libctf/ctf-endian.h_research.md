# Research: sources/binutils-gdb/libctf/ctf-endian.h

Source group: `group-000513-ca6435c6962d`
Grouped report: `Docs/researches/groups/group-000513-ca6435c6962d_research.md`

## `sources/binutils-gdb/libctf/ctf-endian.h`
Purpose: Small portability header for little-endian archive/CTF field conversion.

- Important symbols/configuration:
  - Defines `htole64` and `le64toh` if the platform headers do not provide them.
  - Uses `WORDS_BIGENDIAN` plus `bswap_64` from `swap.h`.
- Dependencies:
  - Consumes `config.h` endianness/header probes.
- Integration role:
  - Shields archive and on-disk metadata code from libc/platform variation.
- Risks:
  - Only covers 64-bit conversion here; callers needing other widths must rely on other helpers.
  - Correctness depends on `WORDS_BIGENDIAN` and `bswap_64` availability matching the actual target.
- Study notes:
  - `ctf-archive.c` uses this directly for archive header and member fields.
