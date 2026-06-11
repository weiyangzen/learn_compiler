# Research: sources/binutils-gdb/sim/d10v/d10v-sim.h

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/d10v/d10v-sim.h`
Purpose: Main D10V simulator private header. It defines the architectural state model, deferred write-back mechanism, memory layout, sign-extension helpers, and convenience macros used throughout the interpreter and opcode semantics.

Important symbols/configuration: `struct simops` is the generated decode/execute descriptor. `enum _ins_type` and `ins_type_counters` back execution statistics. The write-back queue is `struct slot` plus `SLOT_PEND`, `SLOT_FLUSH`, and related macros; semantics code stages register/control-register writes here and flushes after instruction issue. `struct _state` is the singleton architectural state: GPRs, control registers, held stack pointers, accumulators, trace snapshot, execution flags, and sparse memory segments. Memory geometry is encoded by `IMAP_BLOCK_SIZE`, `DMAP_BLOCK_SIZE`, `SEGMENT_SIZE`, and segment counts. PSW/control-register bit macros and helpers like `INC_ADDR`, `RB/RW/RLW`, `SW/SLW`, and `JMP` are pervasive.

Dependencies: Pulls in D10V opcode definitions, simulator core headers, and optionally includes `endian.c` inline when optimized. A global `State` is declared, not per-CPU.

Integration role: This is the shared substrate for `interp.c` and `simops.c`. Generated opcode handlers read/write through these macros, while the interpreter uses the same state layout for fetch/decode/execute and GDB register access.

Risks: The entire target uses a global singleton `State`, so multi-instance or multi-CPU scaling is effectively absent. Macro-heavy deferred write-back hides side effects and ordering constraints. Memory and register accessors assume the caller respects alignment and addressing rules.

Study notes: Understanding `SLOT_*`, PSW macros, and `State` is mandatory before reading `simops.c`; most opcode functions are short only because these macros encode the real execution model.
