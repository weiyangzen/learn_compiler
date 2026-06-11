# Research: sources/binutils-gdb/sim/msp430/msp430-sim.c

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/msp430/msp430-sim.c`
- Purpose: full MSP430/MSP430X simulator runtime. It handles `SIM_DESC` setup, register access, inferior startup, opcode fetch/decode/execute, tracing, CIO emulation, syscall shims, memory operand semantics, and hardware multiplier/MMIO emulation.
- Important symbols/config: `msp430_reg_fetch/store` expose 16 architectural registers with 20-bit width handling; `sim_open` auto-creates default memory regions matching libgloss linker scripts; `msp430_step_once` is the core execution loop using `msp430_decode_opcode`; `get_op`/`put_op` implement operand addressing modes and special MMIO ranges; `maybe_perform_syscall` intercepts call targets `0x00160` and `0x00180..0x001BF`; `msp430_cio` handles TI CIO buffer protocol.
- Dependencies: `opcode/msp430-decode.h`, simulator trace/memory/syscall APIs, `msp430-sim.h` CPU/MMIO state, and BFD entrypoint loading.
- Integration role: this is the authoritative MSP430 ISA and ABI implementation in the visible subset, including target-specific debugger/test harness behaviors like `C$$IO$$`.
- Risks: large monolithic step function mixes decode, semantics, tracing, and host I/O; hardware multiplier side effects are embedded in generic memory reads/writes over magic address ranges; some faults call `fprintf`/`exit` directly instead of routing cleanly through simulator error APIs; 20-bit/16-bit address wrapping rules are subtle and explicitly special-cased.
- Study notes: read `get_op`/`put_op` first for addressing rules, then `do_flags`, then the `MSO_*` switch in `msp430_step_once`; that sequence explains most architectural behavior with the least context switching.
