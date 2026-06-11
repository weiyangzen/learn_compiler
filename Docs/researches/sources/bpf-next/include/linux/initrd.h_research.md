# Research: sources/bpf-next/include/linux/initrd.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/initrd.h`
Purpose: kernel initrd/initramfs state declarations and early-memory handling hooks.  
Important symbols: `rd_image_start`, `rd_size`, `initrd_start/end`, physical initrd location/size, `reserve_initrd_mem()`, `wait_for_initramfs()`, `free_initrd_mem()`, `console_on_rootfs()`.  
Dependencies/integration: ties bootloader-provided initrd, built-in initramfs, and early rootfs population together.  
Risks/study notes: some interfaces are only meaningful with `CONFIG_BLK_DEV_INITRD`; callers must distinguish built-in initramfs symbols from external initrd memory management.
