# Research: sources/binutils-gdb/sim/cr16/cr16-sim.h

Source group: `group-000603-7605deff2200`
Grouped report: `Docs/researches/groups/group-000603-7605deff2200_research.md`

## `sources/binutils-gdb/sim/cr16/cr16-sim.h`
Purpose: central CR16 simulator state and execution header, defining registers, PSR/control-register access, deferred writeback slots, memory access macros, sign-extension helpers, and trap/vector constants. Important symbols are `struct simops`, `struct _state State`, `OP[4]`, `sign_flag`, `SLOT_*`, `GPR/GPR32/CREG` accessors, `SET_PSR_*`, `RW/RLW/SW/SLW`, and `move_to_cr`; `SET_GPR32` and PSR macros encode nontrivial architectural behavior. Dependencies are `opcode/cr16.h` for operand metadata, `bfd.h`, simulator core headers, and external `move_to_cr`. Integration role: shared ABI between decode (`interp.c`), generated opcode table (`gencode.c`/`simops.h`/`table.c`), and instruction semantics (`simops.c`); risks include macro-heavy hidden control flow, global mutable state, and an apparent inconsistency in `SLOT_DUMP` referencing `_8` fields that are not present in `union slot_data` in this visible header.
