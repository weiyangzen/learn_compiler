# Research: sources/binutils-gdb/gdb/stubs/m68k-stub.c

Source group: `group-000358-5d030df206c3`
Grouped report: `Docs/researches/groups/group-000358-5d030df206c3_research.md`

## `sources/binutils-gdb/gdb/stubs/m68k-stub.c`
Purpose: Motorola 68k remote stub that intercepts exceptions, builds/restores full CPU frames, optionally preserves 68881 FP state, and resumes through `rte` using cached exception-frame metadata.

Important symbols/configuration:
- `NUMREGBYTES 180`, `enum regnames`: wide register layout including FP registers/control.
- `Frame` / `gdbFrameStack` / `lastFrame`: linked cache of exception and FP-save frames.
- `SAVE_FP_REGS` / `RESTORE_FP_REGS`: optional 68881 support gated by `__HAVE_68881__`.
- `_catchException`, `_returnFromException`, `initializeRemcomErrorFrame`, `set_debug_traps`.
- `oldExceptionHook` / `exceptionHook`: chaining mechanism to let non-debug exceptions continue to prior handlers.

Dependencies:
- External hooks: `putDebugChar`, `getDebugChar`, `exceptionHandler`, `exceptionHook`.
- Architecture split between 68000 and 68020/68332 via different assembly entry paths and exception-frame sizing.
- Uses `setjmp`/`longjmp` for safe memory probe/write handling on bus errors.

Integration role:
- Replaces exception handlers for broad exception ranges, NMI/level-7, breakpoint trap #1, and FPU traps.
- Maintains enough original frame data to resume either user or supervisor mode correctly.
- Can hand control back to prior exception processing when `continue` resumes into a previously captured non-debug exception frame.

Risks:
- Frame bookkeeping is intricate and easy to corrupt; `lastFrame` and `gdbFrameStack` creep are explicitly mentioned.
- Memory read/write fault handling temporarily repoints vector 2 to `handle_buserror`, which is global and non-reentrant.
- `mem2hex`/`hex2mem` do raw accesses; safety depends entirely on the bus-error trap path.
- FP restore semantics rely on opaque `fsave/frestore` frame bytes stored out-of-band.

Study notes:
- The core design here is exception-frame preservation, not just register snapshotting.
- The comments explain the 68k vectoring model and why the handler reconstructs vector numbers from return addresses on 68000; that is the architectural key.
