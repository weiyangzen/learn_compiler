# Research: sources/bpf-next/fs/ufs/util.h

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/ufs/util.h`
Purpose: Inline helper layer over UFS disk-layout structs, buffer abstractions, bitmaps, fragment accounting, and on-disk pointer access.

Important symbols/configuration:
- Superblock state accessors:
  - `ufs_get_fs_state()`, `ufs_set_fs_state()`
  - `ufs_get_fs_npsect()`, `ufs_get_fs_qbmask()`, `ufs_get_fs_qfmask()`
- Directory-entry helpers:
  - `ufs_get_de_namlen()`, `ufs_set_de_namlen()`, `ufs_set_de_type()`
- Inode uid/gid helpers handling OLD/44BSD/EFT encodings.
- Buffer accessors:
  - `UCPI_UBH()`, `USPI_UBH()`
  - `ubh_get_usb_first/second/third()`
  - `ubh_get_addr{8,16,32,64}()`
  - bitmap mutation/search macros (`ubh_setbit`, `ubh_find_next_zero_bit`, etc.)
- Fragment/block helpers:
  - `ubh_isblockset`, `ubh_clrblock`, `ubh_setblock`
  - `ufs_fragacct()`
- Data-pointer helpers abstract UFS1 vs UFS2 block pointer width.
- `ufs_get_seconds()` returns wrapped unsigned 32-bit time for superblock/group timestamps.

Dependencies:
- Requires `swab.h`, `ufs_fs.h`, and caller-visible `uspi`/`sb` locals for many macros.
- Uses kernel bitmap helpers like `find_next_zero_bit_le`.

Integration role:
- Encapsulates most low-level layout quirks so higher-level UFS code can stay readable.

Risks:
- Several comments say “XXX this seems wrong” for 44BSD dirent name-length handling; this is an explicit hotspot.
- Macros such as `ubh_get_addr16/32/64` are subtle and easy to misuse because they bake in size/shift assumptions.
- Inline time helper intentionally wraps at 32 bits; callers must understand the Y2038/Y2106 comment.

Study notes:
- This header is where most UFS “format quirks” live.
- The UFS1/UFS2 pointer abstraction helpers are especially relevant when tracing inode block mapping code.
