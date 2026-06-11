# Research: sources/binutils-gdb/sim/d10v/simops.c

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/d10v/simops.c`
Purpose: Handwritten D10V instruction semantics plus optional tracing and newlib-style trap/syscall handling.

Important symbols/configuration: `move_to_cr` enforces PSW/control-register write rules and SP bank switching. Under `DEBUG`, tracing helpers format decoded operands and values using `State.ins_type` and BFD line lookup. The bulk of the file is `OP_<opcode>` functions implementing arithmetic, moves, loads/stores, branches, repeat control, flag ops, accumulator math, traps, and memory alignment checks. `OP_5F00` implements trap behavior, including target-newlib syscalls via host callbacks and direct host libc calls.

Dependencies: Depends heavily on `d10v-sim.h` macros (`SET_GPR`, `ACC`, `RW`, `JMP`, `PSW_*`, `SLOT_*`), generated `simops.h` declarations, BFD for debug line mapping, and callback/newlib syscall interfaces.

Integration role: `interp.c` decodes an instruction to `struct simops`, then calls these handlers. They are the architectural truth for execution, flag setting, exceptions, and trap behavior. The deferred write-back model is encoded here by using `SET_*` macros instead of direct stores.

Risks: Very macro-dense and stateful; correctness depends on deferred slot flushing and on subtle PSW rules in `move_to_cr`. Many instructions enforce legality with simulator halts instead of recoverable faults. Trap 15 mixes host syscalls and callback I/O, so portability and determinism vary across hosts.

Study notes: Start with `move_to_cr`, then skim representative families: ALU (`add`, `sub`), memory (`ld`/`st`), control flow (`bra`, `jmp`, `rep`), and `trap`. The trace helpers are also useful because they encode how operands are interpreted across instruction formats.
