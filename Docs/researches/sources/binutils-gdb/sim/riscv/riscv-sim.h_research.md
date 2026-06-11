# Research: sources/binutils-gdb/sim/riscv/riscv-sim.h

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/riscv-sim.h`
- Purpose: architecture state definitions and public simulator-local declarations for RISC-V.
- Important symbols/config: `struct riscv_sim_cpu` with GPR/FPR unions using ABI names, `pc`, and CSR struct generated from `opcode/riscv-opc.h`; `struct riscv_sim_state` tracks LR/SC reservations; `DEFAULT_MEM_SIZE`; `RISCV_XLEN(cpu)`.
- Dependencies/integration: shared by `interp.c` and `sim-main.c`; CSR layout follows opcode header macros; GNU sim arch state is accessed via `RISCV_SIM_CPU`/`RISCV_SIM_STATE`.
- Risks/study notes: reservation tracking is a linked list on simulator state, so correctness depends on explicit maintenance in atomic instructions.
