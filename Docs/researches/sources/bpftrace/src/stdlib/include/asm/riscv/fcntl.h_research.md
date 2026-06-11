# Research: sources/bpftrace/src/stdlib/include/asm/riscv/fcntl.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/riscv/fcntl.h`
Purpose: expose open/fcntl/lock constants and `flock` layouts for RISC-V. Important symbols: `O_*`, `F_*`, `LOCK_*`, `F_OWNER_*`, `struct f_owner_ex`, `struct flock`, `struct flock64`; depends on `linux/types.h` and `__BITS_PER_LONG` for 32-bit-only `F_*64` command definitions. Integration role: ABI-defining header for syscalls and any userspace code constructing fcntl/ioctl-compatible data structures. Risks/study notes: bit values and struct field types are ABI-critical; `O_SYNC` is intentionally encoded as `__O_SYNC|O_DSYNC`, and `O_TMPFILE` uses the legacy “fail on old kernels” composition.
