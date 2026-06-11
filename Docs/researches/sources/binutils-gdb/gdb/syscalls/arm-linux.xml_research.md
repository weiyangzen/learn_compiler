# Research: sources/binutils-gdb/gdb/syscalls/arm-linux.xml

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/arm-linux.xml`
- Purpose: generated ARM Linux syscall catalog with GDB grouping annotations, covering both legacy ARM EABI/OABI-era entries and newer Linux syscalls.
- Important data: comments cite `arch/arm/tools/syscall.tbl` and `arch/arm/include/uapi/asm/unistd.h`. The table includes obsolete/removed syscall names retained in-place with comments, time64 variants (`403+`), ARM-private calls (`ARM_breakpoint`..`ARM_get_tls` at `983041-983046`), and grouping tags on many entries.
- Dependencies/integration: this is architecture- and ABI-specific metadata consumed by GDB; unlike simpler arches, ARM visibly merges multiple kernel sources and retains removed historical numbers for compatibility/reference.
- Risks/study notes: removed syscalls remain present, so presence does not imply runtime availability. The mixture of legacy, time64, and ARM-private pseudo-syscalls makes this file especially useful for ABI-history study but risky for naïve tooling that assumes monotonic modern Linux coverage.
