# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fcntl.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fcntl.h`
- Purpose: Linux UAPI supplement to `fcntl`, `*at`, and related descriptor/path operation constants, including seals, rw-hints, delegations, directory notification flags, and special dirfd/fd namespace values.
- Important symbols/configuration: Linux-specific commands `F_SETLEASE` through `F_SET_FILE_RW_HINT`, sealing flags `F_SEAL_*`, write-life hints `RWH_WRITE_LIFE_*`, `struct delegation`, `DN_*` notify bits, `AT_*` generic and per-syscall flags, and special negative dirfd/fd values like `AT_FDCWD`, `PIDFD_SELF_THREAD`, `FD_INVALID`.
- Dependencies: includes `asm/fcntl.h`, `linux/openat2.h`, and `linux/types.h`; this layers Linux extensions on top of arch-specific `fcntl` basics.
- Integration role: provides constants needed by syscall decoders and userspace that interact with `fcntl`, `renameat2`, `unlinkat`, `name_to_handle_at`, `execveat2`, and pidfd-/namespace-root-related APIs.
- Risks: several `AT_*` values intentionally overlap across syscalls and are only meaningful in context; generic decoders must know the specific syscall to avoid false interpretations. Negative special-fd values are also ABI-significant and easy to mishandle.
- Study notes: separate the truly generic flags from syscall-specific undefined-behavior flags; the comments explicitly explain overlap policy and are part of the ABI usage contract.
