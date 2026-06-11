# Research: sources/bpf-next/arch/xtensa/kernel/syscalls/Makefile

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/kernel/syscalls/Makefile`
- Purpose: generate Xtensa syscall-number and syscall-table headers from `syscall.tbl`.
- Key symbols/config: emits `arch/.../include/generated/uapi/asm/unistd_32.h` via `syscallhdr.sh --emit-nr` and `arch/.../include/generated/asm/syscall_table.h` via `syscalltbl.sh`.
- Dependencies/integration: `syscall.c` includes the generated kernel table header; userspace ABI headers come from the generated uapi header.
- Risks/study notes: build-time generation means table edits must keep scripts and table format aligned. The file explicitly creates output directories with `$(shell mkdir -p ...)`, so header generation is assumed during normal builds.
