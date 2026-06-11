# Research: sources/binutils-gdb/gdb/stubs/sparc-stub.c

Source group: `group-000358-5d030df206c3`
Grouped report: `Docs/researches/groups/group-000358-5d030df206c3_research.md`

## `sources/binutils-gdb/gdb/stubs/sparc-stub.c`
Purpose: SPARC remote stub that traps low-level exceptions, spills register windows, exposes core register state to GDB, and safely handles memory faults during protocol-driven memory access.

Important symbols/configuration:
- `NUMREGS 72`, `enum regnames`: global/out/local/in windows plus FP placeholders and control registers.
- `trap_low`: major assembly entry that handles invalid-window recovery, trap-stack switching, register capture, and `rett`-based resume.
- `hard_trap_info[]`: trap-type to signal mapping and list of commandeered traps.
- `set_mem_fault_trap`, `mem_err`, `mem2hex`, `hex2mem`: temporary trap redirection for fault-tolerant memory access.
- `handle_exception(unsigned long *registers)`: packet processor and register marshaler.

Dependencies:
- External: `putDebugChar`, `getDebugChar`, `exceptionHandler`, `flush_i_cache`.
- Deep dependence on SPARC register windows, `psr/wim/tbr`, and trap semantics.
- Assumes specific trap types for breakpoint (`ta 1`) and memory exceptions.

Integration role:
- Rebinds selected hardware traps to `trap_low`.
- Converts live SPARC windowed register state into flat GDB register ordering by combining saved globals/outs with locals/ins from the stack frame.
- Flushes I-cache on continue, acknowledging self-modifying code/breakpoint writes.

Risks:
- Floating-point state is declared in the register map but not actually implemented; `g` fills FPU registers with zeroes.
- Memory-fault handling temporarily steals trap 9; unsafe if nested faults or unrelated accesses occur simultaneously.
- Trap handler reentrancy is manually tracked with `in_trap_handler`; recursion paths are delicate.
- Resume path must preserve CWP bits in `PSR`; `G` explicitly masks them, which is correct but easy to regress.

Study notes:
- `trap_low` is the heart of the file; most of the stub’s correctness comes from that assembly, not the C packet loop.
- Compare register serialization in `g`/`G` with the enum layout to understand how SPARC windows are flattened for GDB.
