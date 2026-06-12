# Research: sources/gcc/libgcc/config/rs6000/freebsd-unwind.h

## Purpose
Adds PowerPC64 FreeBSD-specific unwind context fixups for recovering `r2` when standard unwind info does not describe it.

## Important APIs/data structures
- Defines `R_LR` and `MD_FROB_UPDATE_CONTEXT`.
- Implements `frob_update_context`.

## Control flow
- On 64-bit builds, `frob_update_context` checks whether `r2` is marked unsaved.
- It pattern-matches PLT or long-branch stub instructions at the current PC or the saved LR target; when appropriate, it computes the saved `r2` location and updates the unwind context.

## Dependencies
- Depends on generic unwinder context types and PowerPC instruction encodings.

## Integration points
- Included by the libgcc unwinder to make stack walking across FreeBSD-generated stubs reliable.

## Risks
- Stub recognition is instruction-pattern based and therefore sensitive to ABI/linker changes.

## Test/build signals
- Best tested by unwinding across PLT calls and function-pointer calls on PowerPC64 FreeBSD.

