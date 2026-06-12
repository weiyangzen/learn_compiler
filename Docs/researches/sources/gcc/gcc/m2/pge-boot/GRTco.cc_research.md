# Research: sources/gcc/gcc/m2/pge-boot/GRTco.cc

## Purpose
This file provides a dummy coroutine/thread primitive layer for the bootstrap runtime. It satisfies symbol dependencies for coroutine and semaphore operations without implementing real threading behavior.

## Important APIs/data structures
- No custom data structures are defined.
- Stubbed synchronization functions: `RTco_wait`, `RTco_signal`, `RTco_signalThread`, and `RTco_waitThread`.
- Stubbed initialization/query functions: `RTco_init`, `RTco_initSemaphore`, `RTco_currentThread`, `RTco_initThread`, and `RTco_select`.
- `RTco_transfer` is a no-op transfer primitive.
- `_M2_RTco_init` and `_M2_RTco_finish` are empty lifecycle hooks.

## Control flow
Every operation either does nothing or returns `0`. There is no hidden state, scheduler, semaphore table, or thread creation path in this implementation.

## Dependencies
- None beyond the C/C++ linkage macros and compiler attributes in the file itself.

## Integration points
- Other bootstrap runtime modules can link against coroutine/thread symbols even when the full coroutine runtime is absent.
- Code that checks for success through return values will see `0` from every creator/query function.

## Risks
- This is a compatibility stub, not a real implementation. Any code expecting actual synchronization, thread identity, or coroutine transfer semantics will silently get no behavior.
- Returning `0` for every thread or semaphore identifier can collapse distinct logical entities into the same sentinel value.
- The lack of diagnostics means misuse can look like valid execution until higher-level invariants fail.

## Test/build signals
- The file is explicitly labeled as dummy access to thread primitives, so tests should treat it as a bootstrap/linkability shim.
- Empty `_init` and `_finish` hooks confirm there is no internal state to validate in this variant.
