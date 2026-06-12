# Research: sources/gcc/libatomic/config/ia64/host-config.h

## Purpose
Configures IA-64 libatomic to expose cheaper relaxed and acquire-release special cases, reflecting that avoiding full synchronization is valuable on this target.

## Important APIs/Data Structures
- `WANT_SPECIALCASE_RELAXED` requests a dedicated relaxed path.
- `WANT_SPECIALCASE_ACQREL` requests a dedicated acquire-release path.
- `#include_next <host-config.h>` passes control to the common host configuration afterward.

## Control Flow
There is no runtime logic. The header only sets preprocessor flags that generic atomics sources inspect when choosing which builtin memory orders to issue.

## Dependencies
- Generic libatomic source files that honor `WANT_SPECIALCASE_RELAXED` and `WANT_SPECIALCASE_ACQREL`.
- The next host configuration layer for locking/protection defaults.

## Integration Points
The generic compare-exchange and similar width-generic sources use these macros to map requested memory models onto IA-64-specific fast paths instead of always collapsing to seq_cst. This is a policy layer, not an implementation layer.

## Risks
Because the file contains only high-level flags, the real correctness burden falls on generic code respecting those flags consistently. If a future generic file forgets to test `WANT_SPECIALCASE_ACQREL`, IA-64 silently loses the intended optimization.

## Test/Build Signals
Compilation with IA-64 should show acq_rel and relaxed branches being emitted in generic atomics. Performance-sensitive tests comparing seq_cst-heavy versus acq_rel/relaxed code paths are the most useful signal that the optimization request is actually taking effect.
