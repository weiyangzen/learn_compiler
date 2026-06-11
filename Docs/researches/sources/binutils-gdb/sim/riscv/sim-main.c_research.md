# Research: sources/binutils-gdb/sim/riscv/sim-main.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/riscv/sim-main.c`
- Purpose: main RISC-V decode/execute implementation, register/CSR accessors, CPU init, and argv/env stack setup.
- Important symbols/config: opcode hash table `riscv_hash`; XLEN guards `RISCV_ASSERT_RV32/RV64`; execution split into `execute_i`, `execute_m`, `execute_a`, `execute_c`; `step_once`; register callbacks `reg_fetch`/`reg_store`; `initialize_cpu`; `initialize_env`.
- Dependencies/integration: depends on `opcode/riscv.h` and `riscv_opcodes` for decode/match tables, GNU sim memory APIs for aligned/unaligned accesses, `sim_syscall` for `ecall`, and `sim/sim-riscv.h` register-number constants.
- Risks/study notes: implementation is intentionally partial, with many unhandled instructions/extensions trapping to `SIGILL`; compressed-extension enablement is driven by `misa & 4`; CSR writes mostly treat registers as immutable except `fcsr` subfields; `initialize_env` fabricates a flat userspace stack in default memory and assumes `DEFAULT_MEM_SIZE` backing exists.
