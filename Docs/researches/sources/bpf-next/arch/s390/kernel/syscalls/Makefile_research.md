# Research: sources/bpf-next/arch/s390/kernel/syscalls/Makefile

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/syscalls/Makefile`
- Kbuild rules for generating s390 syscall UAPI and internal headers from `syscall.tbl`.
- Produces `arch/.../include/generated/uapi/asm/unistd_64.h` via `scripts/syscallhdr.sh` and `arch/.../include/generated/asm/syscall_table.h` via `scripts/syscalltbl.sh`.
- `common,$*` ABI selection matches the table format in this arch, and `targets` ensures generated files are tracked for incremental builds.
- Integration role: feeds `syscall.c` and exported UAPI numbers.
- Risks/study notes: generated-header workflow is part of the syscall ABI surface; changes in `syscall.tbl` or scripts alter both kernel dispatch and userspace numbering.
