# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/default-cie-version.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/default-cie-version.s`
Purpose: minimal CFI smoke test. With only `.cfi_startproc/.cfi_endproc`, it isolates default CIE version/emission behavior from unrelated instructions. Integration role is EH/CFI defaults; risk is backend changes altering emitted unwind metadata without visible assembly-level changes.
