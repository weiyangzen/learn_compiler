# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-fcsr-32.xml

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-fcsr-32.xml`
Purpose: target description for 32-bit RISC-V CPU plus FPU with a single `fcsr` CSR. It defines the `org.gnu.gdb.riscv.cpu` register set and a float-valued `org.gnu.gdb.riscv.fpu` set ending with `<reg name="fcsr" bitsize="32" type="int"/>`. Integration role is remote/tdesc-driven register layout testing. Risk/study note: there are no separate `fflags`/`frm` registers here.
