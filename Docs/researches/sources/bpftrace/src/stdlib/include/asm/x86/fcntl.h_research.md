# Research: sources/bpftrace/src/stdlib/include/asm/x86/fcntl.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/x86/fcntl.h`
Purpose: x86 file-control constant and structure ABI header. Important symbols: identical generic `O_*`, `F_*`, `LOCK_*`, `struct flock`, `struct flock64`, `struct f_owner_ex`; depends on `linux/types.h` and `__BITS_PER_LONG`. Integration role: used by userspace/kernel boundary code that opens files, configures descriptors, or sets locks. Risks/study notes: x32/i386/amd64 differences enter via included type widths rather than this file’s literal text.
