# Research: sources/elfutils/libelf/elf32_getphdr.c

Source group: `group-004715-a1382ce568be`
Grouped report: `Docs/researches/groups/group-004715-a1382ce568be_research.md`

## `sources/elfutils/libelf/elf32_getphdr.c`
Purpose: loads or returns the program header table, handling mmap-backed files, fd-backed files, endianness conversion, alignment constraints, and lazy allocation.

Important symbols/configuration:
- `__elfw2(...,getphdr_wrlock)` is the real loader; public `elfw2(...,getphdr)` wraps it with a write lock.
- Fast path returns cached `elf->state...phdr`.
- Validates class and uses `__elf_getphdrnum_rdlock` plus `ehdr->e_phoff` to determine existence and bounds.
- For mapped files:
  - uses mapped data directly when byte order matches and alignment is acceptable
  - otherwise allocates, copies, and/or converts fields with `CONVERT_TO`
- For fd-backed files:
  - allocates buffer, reads via `pread_retry`, converts in place with `CONVERT`
- Sets `ELF_F_MALLOCED` and sometimes `ELF_F_DIRTY` on allocated program-header buffers.

Dependencies:
- `libelfP.h`, `common.h`, plus libc allocation/assert headers.
- Internal helpers/macros: `ELFW`, `MY_ELFDATA`, `ALLOW_UNALIGNED`, `CONVERT`, `CONVERT_TO`, `pread_retry`.

Integration role:
- Core lazy materialization path for `Phdr` access across read and write modes.
- Centralizes byte-order and alignment adaptation for program headers.

Risks:
- The `ELF_F_DIRTY` flag is set when mmap data is copied because of conversion/alignment; callers need to understand that cached in-memory headers may now diverge from original backing storage.
- Multiple validity checks guard offset arithmetic, but failures collapse to generic invalid-data/error codes.
- Behavior differs depending on mmap/fd path and host alignment support.

Study notes:
- Direct mapped-data reuse is an optimization; conversion forces ownership transfer into libelf-managed memory.
- This file is a good reference for libelf’s “use mapped bytes if safe, else copy/convert” pattern.
