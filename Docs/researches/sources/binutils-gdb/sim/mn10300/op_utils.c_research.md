# Research: sources/binutils-gdb/sim/mn10300/op_utils.c

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/mn10300/op_utils.c`
- Purpose: handwritten ALU/syscall helpers used by MN10300 instruction semantics.
- Important symbols/config: `genericAdd`, `genericSub`, `genericCmp`, `genericOr`, `genericXor`, `genericBtst` update `State.regs` and `PSW`; `do_syscall` marshals trap-0 arguments from registers/stack and routes to simulator syscall support.
- Dependencies: uses `mn10300-sim.h` register/memory macros, `sim-syscall` APIs, callback syscall translation, and halt signaling.
- Integration role: likely called from generated instruction handlers, either directly or via inlining through `sim-main.c`.
- Risks: arithmetic flag logic is handwritten and architecture-specific, so subtle carry/overflow bugs would surface here; syscall argument extraction is stack-layout dependent; `do_syscall` uses global `simulator` rather than the passed `sd` for halting and CPU lookup.
- Study notes: this file is the small, high-signal place to verify integer condition-code behavior without reading generated semantics.
