# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/csr-insns-read-only.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr-insns-read-only.s`
Purpose: operand-form matrix for CSR instructions, especially read-only CSRs like `cycle` and side-effect rules for `csrrw/csrrs/csrrc` variants. It covers explicit instructions plus pseudos (`csrw`, `csrr`, `rdtime`, `frcsr`, etc.) with `zero` and immediate-zero cases, which matter because write behavior depends on operand values. Integration role is assembler acceptance/encoding policy; risk is mishandling special zero-register cases or over-permissive writes to read-only CSRs.
