# Research: sources/bpftrace/src/stdlib/include/asm/s390/fcntl.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/fcntl.h`
Purpose: expose s390 open/fcntl/locking constants and `flock` layouts. Important symbols: same `O_*`, `F_*`, `LOCK_*`, `struct flock`, `struct flock64`, `struct f_owner_ex` set as the RISC-V/x86 copies, depending on `linux/types.h` and `__BITS_PER_LONG`. Integration role: ABI header for file-control syscalls and structure packing. Risks/study notes: although named per-arch, this is generic content; consumers should still treat constant values and field widths as ABI-defining.
