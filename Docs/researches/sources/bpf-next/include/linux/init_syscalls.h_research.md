# Research: sources/bpf-next/include/linux/init_syscalls.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/init_syscalls.h`
Purpose: init-time filesystem/syscall-like helpers used before normal userspace/syscall context exists.  
Important symbols: `init_mount`, `init_umount`, `init_chdir`, `init_mkdir`, `init_pivot_root`, and similar wrappers, all annotated `__init`.  
Dependencies/integration: used by early boot/initramfs/rootfs setup code.  
Risks/study notes: these functions live in init memory and disappear later; callers must be boot-only.
