# Research: sources/bpftrace/src/stdlib/include/asm/riscv/posix_types.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/riscv/posix_types.h`
Purpose: define RISC-V kernel-visible scalar typedefs and size-dependent POSIX base types. Important symbols: `__kernel_long_t`, `__kernel_ulong_t`, inode/mode/pid/uid types, `__kernel_size_t` split on `__BITS_PER_LONG`, `__kernel_off_t`, `__kernel_loff_t`, `__kernel_time64_t`, etc. Integration role: foundational ABI typedef layer consumed by `linux/types.h`-style headers and struct definitions like `flock`. Risks/study notes: 32-bit vs 64-bit branches materially alter `size_t`, `ssize_t`, and pointer-difference widths; `__kernel_time_t` is hidden under `!__KERNEL__`, so inclusion context matters.
