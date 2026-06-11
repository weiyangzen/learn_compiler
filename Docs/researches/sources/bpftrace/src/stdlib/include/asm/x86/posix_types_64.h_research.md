# Research: sources/bpftrace/src/stdlib/include/asm/x86/posix_types_64.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/x86/posix_types_64.h`
Purpose: x86-64-specific POSIX type overrides before generic fallback. Important symbols: defines `__kernel_old_uid_t`, `__kernel_old_gid_t` as `unsigned short`, `__kernel_old_dev_t` as `unsigned long`, then includes `asm-generic/posix_types.h`. Integration role: preserves legacy x86-64 UAPI widths while delegating the rest to generic definitions. Risks/study notes: only “old” legacy types are specialized here; these still matter for older structs and syscall interfaces.
