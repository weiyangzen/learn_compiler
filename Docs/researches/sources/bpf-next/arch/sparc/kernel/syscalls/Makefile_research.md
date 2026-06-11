# Research: sources/bpf-next/arch/sparc/kernel/syscalls/Makefile

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/syscalls/Makefile`
- Purpose: generates SPARC syscall-number and syscall-table headers from `syscall.tbl`.
- Important symbols/config: outputs `arch/$(SRCARCH)/include/generated/uapi/asm/unistd_{32,64}.h` and `.../generated/asm/syscall_table_{32,64}.h` via `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.
- Dependencies: Kbuild `if_changed`, `CONFIG_SHELL`, and the manifest `syscall.tbl`.
- Integration/risk/study: this is the build bridge between table data and both user ABI headers and assembly/C dispatch tables; any table edits rely on these generated artifacts.
