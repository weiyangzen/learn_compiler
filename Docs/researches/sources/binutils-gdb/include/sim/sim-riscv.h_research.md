# Research: sources/binutils-gdb/include/sim/sim-riscv.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-riscv.h`
- Purpose: RISC-V simulator/GDB register numbering, including dynamic CSR expansion.
- Important symbols: ordered integer and FP register enum, aliases like `SIM_RISCV_FP_REGNUM`, and CSR range generation via `DECLARE_CSR` inclusion of `opcode/riscv-opc.h`.
- Dependencies: tightly coupled to `opcode/riscv-opc.h`; comment says ordering must match GDB `riscv-tdep`.
- Integration role: unifies debugger numbering for core regs and all CSRs known to the opcode header.
- Risks/study notes: changing CSR macro source affects enum values after FP regs; this header is not self-contained in semantic terms because CSR population comes from another file.
