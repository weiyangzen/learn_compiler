# Research: sources/bpftrace/src/stdlib/include/asm/s390/posix_types.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/posix_types.h`
Purpose: s390-specific overrides for POSIX/kernel base types before falling back to `asm-generic/posix_types.h`. Important symbols: arch-specific definitions of `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_old_dev_t`, optional old uid/gid under `__KERNEL__`, then different 31/64-bit forms of inode/mode/ipc pid/uid/gid/pointer diff and `__kernel_sigset_t` on s390x. Integration role: preserves s390 ABI quirks rather than using the purely generic model. Risks/study notes: unusual pattern of defining typedefs and same-name macros is intentional for generic-header coordination; the 32/64-bit branch materially changes widths.
