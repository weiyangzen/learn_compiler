# Research: sources/binutils-gdb/gdb/stubs/sh-stub.c

Source group: `group-000358-5d030df206c3`
Grouped report: `Docs/researches/groups/group-000358-5d030df206c3_research.md`

## `sources/binutils-gdb/gdb/stubs/sh-stub.c`
Purpose: Renesas SH stub combining remote protocol handling, SH-specific software single-step by trap insertion, vector-table/bootstrap setup for SH1/SH2, and on-chip serial I/O support.

Important symbols/configuration:
- `NUMREGBYTES 112`, `enum regnames`: register layout including performance counters/PLR slots.
- Instruction masks/opcodes (`BF_INSTR`, `BRA_INSTR`, `SSTEP_INSTR`, etc.) drive `doSStep`.
- `instrBuffer` / `stepped`: single-step patch bookkeeping.
- `vectable`: SH1/SH2 vector table image placed at VBR base.
- `INIT`, `BINIT`, `init_stack`, `stub_stack`: startup/runtime stack model.
- Serial register macros (`SMR1`, `SCR1`, `SSR1`, `RDR1`, `TDR1`) and `init_serial`.

Dependencies:
- Depends on SH exception model, VBR layout, and memory-mapped UART/board control registers.
- Uses `setjmp`/`longjmp` for bus-error recovery.
- Assumes optimization for inline-generated exception handlers, per header comment.

Integration role:
- Can act as early boot code (`BINIT`/`INIT`) and installs a full exception vector table on SH1/SH2.
- `handle_exception` dispatches either monitor mode or GDB mode based on `ingdbmode`.
- Uses serial channel 1 as the remote transport.

Risks:
- `doSStep` patches target instructions in place; correctness depends on writable instruction memory and no concurrent execution.
- Exception code generation is macro/inline-asm heavy and architecture-variant-sensitive.
- Bus-error suppression relies on global `dofault`; that is a coarse, non-thread-safe control.
- The visible file is SH1/SH2-centric; partial support for other SH family members is mostly commentary, not shown implementation.

Study notes:
- Pay attention to `doSStep`/`undoSStep`: this file computes next-PC from decoded SH branch forms rather than using a CPU trace flag.
- The serial and vector-table code make this file closer to a board bring-up stub than the more generic protocol-only stubs.
