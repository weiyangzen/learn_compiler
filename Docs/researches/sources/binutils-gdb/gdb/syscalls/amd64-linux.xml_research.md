# Research: sources/binutils-gdb/gdb/syscalls/amd64-linux.xml

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/amd64-linux.xml`
- Purpose: generated x86-64 Linux syscall metadata with GDB-specific group classification.
- Important data: sourced from `arch/x86/entry/syscalls/syscall_64.tbl`; includes classic low numbers (`read=0`, `write=1`) through newer entries like `mseal=462` and xattr-at `463-466`. It also preserves architecture-specific entries such as `uretprobe=335`.
- Dependencies/integration: depends on the syscall table format from the Linux x86 tree plus the XML defaults/XSL pipeline that injects `groups`. The result is a target-specific ABI description GDB can use for syscall naming and grouping.
- Risks/study notes: x86-64 includes legacy/odd entries (`create_module`, `query_module`, `afs_syscall`, `tuxcall`) alongside modern ones, so consumers must not assume current usability from presence alone. Compare with AArch64/ARM to see how numbering and availability differ per architecture even when names overlap.
