# Research: sources/bpf-next/arch/powerpc/kernel/syscalls/Makefile

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/syscalls/Makefile`
- Purpose: generates architecture syscall number headers and syscall table include files from `syscall.tbl`.
- Important symbols/config: targets for `unistd_32.h`, `unistd_64.h`, `syscall_table_32.h`, `syscall_table_64.h`, `syscall_table_spu.h`; scripts `syscallhdr.sh` and `syscalltbl.sh`; ABI selectors like `common,nospu,32`.
- Dependencies: Kbuild `if_changed`, generated include directories under `arch/$(SRCARCH)/include/generated/{asm,uapi/asm}`, and the syscall metadata file.
- Integration role: build-time source of truth transformation from the declarative syscall table into headers consumed by `systbl.c` and userspace UAPI includes.
- Risks: ABI tags in rules must match `syscall.tbl`; generation happens via `$(shell mkdir -p ...)`, so build environment assumptions matter.
- Study notes: this file explains how one table feeds both kernel dispatch arrays and exported syscall-number headers.
