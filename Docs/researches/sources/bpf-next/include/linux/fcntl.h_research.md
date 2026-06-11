# Research: sources/bpf-next/include/linux/fcntl.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fcntl.h`
- Purpose: internal VFS/open/fcntl flag validation and lock-command classification layer on top of UAPI `fcntl`.
- Important symbols: `VALID_OPEN_FLAGS`, `VALID_RESOLVE_FLAGS`, `OPEN_HOW_SIZE_VER0/LATEST`, `force_o_largefile()`, and `IS_GETLK*` / `IS_SETLK*` / `IS_SETLKW*` families.
- Dependencies/integration: extends `<uapi/linux/fcntl.h>` with kernel build-time config knowledge like `CONFIG_ARCH_32BIT_OFF_T` and `BITS_PER_LONG`.
- Risks/study notes: lock-command classification is architecture-dependent; on 64-bit, native `F_GETLK/F_SETLK/F_SETLKW` are treated as the 64-bit form. `OPEN_HOW_SIZE_LATEST` is versioning glue for extensible syscalls like `openat2()`.
