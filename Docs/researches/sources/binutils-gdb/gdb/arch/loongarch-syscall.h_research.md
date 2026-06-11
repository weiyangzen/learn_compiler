# Research: sources/binutils-gdb/gdb/arch/loongarch-syscall.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/loongarch-syscall.h`
- Purpose: exports LoongArch Linux syscall numbers as an enum for debugger-side syscall decoding.
- Important symbols: `enum loongarch_syscall` with Linux generic and LoongArch-specific numbering, including gaps and the terminal `loongarch_sys_syscalls = 463`.
- Dependencies/integration: purely declarative; meant for target-dependent syscall handling or XML/syscall mapping code elsewhere in GDB.
- Risks/study notes: the file explicitly tracks kernel UAPI headers, so version drift is the main risk. Numeric gaps are intentional and should not be “cleaned up”.
