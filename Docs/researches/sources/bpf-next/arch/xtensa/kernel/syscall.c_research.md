# Research: sources/bpf-next/arch/xtensa/kernel/syscall.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/syscall.c`
- Purpose: syscall table definition plus a few Xtensa-specific syscall wrappers and mmap area selection logic.
- Key symbols/config: `sys_call_table[]` is generated from `asm/syscall_table.h`; `xtensa_shmat()` wraps `do_shmat()` with `SHMLBA`; `xtensa_fadvise64_64()` reorders arguments to `ksys_fadvise64_64()`. `arch_get_unmapped_area()` enforces shared-mapping color alignment under `CONFIG_MMU`.
- Dependencies/integration: generated headers come from `kernel/syscalls/Makefile` and `syscall.tbl`. `arch_get_unmapped_area()` integrates with VMA iteration and Xtensa cache aliasing rules.
- Risks/study notes: shared mapping placement is not generic Linux logic; it exists to avoid cache aliasing violations. Any syscall number/table mismatch between generated headers and assembly trampolines would be ABI-breaking.
