# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-loading-06.xml

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-loading-06.xml`
Purpose: minimal RISC-V target description used to test XML target-description loading for a 32-bit core plus 32-bit FPU registers. Key config is `architecture=riscv` with `org.gnu.gdb.riscv.cpu` and `org.gnu.gdb.riscv.fpu`; integration is via GDB tdesc parsing, and the main study point is register ordering/types because there are no CSR edge cases here.
