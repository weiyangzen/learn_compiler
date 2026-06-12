# Research: sources/gcc/libgcc/config/rs6000/darwin-tramp.S

## Purpose
Implements PowerPC Darwin trampoline setup for nested functions by copying a template stub to executable stack memory, patching in the target and static chain, and flushing caches.

## Important APIs/data structures
- Defines a trampoline template at `Ltrampoline_initial` with patch points `Lfunc` and `Lchain`.
- Exports `___trampoline_setup`.
- Uses `trampoline_size` and `___enable_execute_stack`.

## Control flow
- The template loads the function address and static chain from inline data words and branches through CTR.
- `___trampoline_setup` locates the template, checks the destination size, copies the instructions to the supplied stack area, patches function and chain words, flushes I-cache/D-cache lines, issues `sync/isync`, and enables execute permission on the stack region.
- If the buffer is too small, it aborts via `_abort`.

## Dependencies
- Includes `darwin-asm.h`.
- Depends on Darwin executable-stack support and cache-management instructions.

## Integration points
- Supports GCC nested functions and trampolines on Darwin PowerPC targets.

## Risks
- Security-sensitive: it creates executable stack code.
- Cache-flush correctness is mandatory; stale instructions would execute old contents.

## Test/build signals
- Tests should validate nested function calls, repeated setup, and correct static-chain capture on Darwin PowerPC.

