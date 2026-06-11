# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-loading-01.xml

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-loading-01.xml`
Purpose: 64-bit RISC-V target description where CSR registers live in a separate `org.gnu.gdb.riscv.csr` feature. It defines CPU regs, double-capable FP regs, then separate `fflags`, `frm`, and `fcsr`. Integration role is testing tdesc feature loading/merging across split features.
