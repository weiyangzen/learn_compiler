# Research: sources/binutils-gdb/sim/m68hc11/m68hc11-sim.h

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/m68hc11/m68hc11-sim.h`
- Purpose: central CPU/model header for the 68HC11/68HC12 simulator, defining CPU state, register accessors, memory helpers, CCR update helpers, stack semantics, and execution support APIs.
- Important symbols/configuration: `struct m68hc11_sim_cpu` is the main per-CPU state; `enum cpu_type`, `enum M6811_Special`, register-number macros, IO mapping helpers, bank-switch fields (`bank_start/end/virtual/shift`), and many inline helpers (`memory_read*`, `cpu_fetch*`, push/pop, CCR updates).
- Dependencies/integration: pulls in simulator base headers, opcode definitions, signal/types headers, and `interrupts.h`; used by the interpreter and device code to access registers, mapped IO space, cycles, and stack conventions for both HC11 and HC12.
- Risks/study notes: duplicate include of `opcode/m68hc11.h` is harmless but noisy; stack helpers intentionally differ between HC11 and HC12 and are easy to misuse; `memory_read/write*` halt via `cpu_memory_exception` on short transfers; bank translation exists but raw memory helpers use 16-bit addresses directly, so study where `phys_to_virt` is actually applied.
