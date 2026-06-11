# Research: sources/bpf-next/include/uapi/linux/fcntl.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fcntl.h`
- Purpose: Linux-specific `fcntl` commands, file seals, rw-hint enums, delegation struct, directory-notify bits, special fd constants, and `AT_*` flag namespace.
- Important symbols: `F_SETLEASE`..`F_SETDELEG`, `F_ADD_SEALS`/`F_GET_SEALS` with `F_SEAL_*`, `RWH_WRITE_LIFE_*`, `struct delegation`, `DN_*`, `AT_FDCWD`, pidfd/nsfs special negative fds, generic and per-syscall `AT_*` flags.
- Dependencies/integration/risk: extends arch `asm/fcntl.h` and shares flag values across different syscalls on purpose. Study note: several `AT_*` constants intentionally overlap, so misuse across syscalls is undefined behavior rather than type-safe.
