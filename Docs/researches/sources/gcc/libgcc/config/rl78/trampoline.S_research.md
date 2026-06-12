# Research: sources/gcc/libgcc/config/rl78/trampoline.S

## Purpose
Implements nested-function trampoline support for RL78 using a fixed trampoline pool instead of stack-resident executable stubs.

## Important APIs/data structures
- Defines six static `trampoline_n` stubs plus metadata slots `trampoline_frame_n`, `trampoline_stub_n`, `trampoline_chain_n`, and `trampoline_addr_n`.
- Exports `___trampoline_init` and `___trampoline_uninit`.
- Metadata record fields are described by `TO_FRAME`, `TO_STUB`, `TO_CHAIN`, `TO_ADDR`, and `TO_SIZE`.

## Control flow
- Each trampoline stub loads a saved static chain into `r14`, loads the real target address, and branches to it.
- `___trampoline_init` scans the pool for a free slot, writes target address, static chain, and owning frame, then returns the stub address.
- `___trampoline_uninit` walks the pool and clears slots whose recorded frame is at or above the current stack frame.

## Dependencies
- Includes `vregs.h`.
- Assumes a fixed number of available trampolines and executable code in static text/data sections.

## Integration points
- Supports GCC nested functions on RL78, where a plain on-stack trampoline pointer is not viable because RAM is not in the first 64K.

## Risks
- Pool exhaustion triggers `brk`, so deep or concurrent nested-function use can hard-fail.
- Lifetime management is heuristic on frame ordering and could mis-handle unusual stack patterns.

## Test/build signals
- Validation should include nested function creation, reuse after frame exit, and exhaustion behavior if possible.

