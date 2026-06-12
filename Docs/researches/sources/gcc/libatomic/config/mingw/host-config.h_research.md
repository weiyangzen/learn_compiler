# Research: sources/gcc/libatomic/config/mingw/host-config.h

## Purpose
Provides the MinGW host-side protection fallback by mapping generic libatomic critical sections onto local `libat_lock_1` and `libat_unlock_1` functions.

## Important APIs/Data Structures
- `protect_start(void *ptr)` acquires a one-address lock and returns a dummy `UWORD` value.
- `protect_end(void *ptr, UWORD dummy)` releases that lock.
- `protect_start_end` marks that protection hooks are supplied.
- Visibility pragmas hide the lock function declarations when supported.

## Control Flow
There is no dynamic branching beyond the lock calls themselves. If `protect_start_end` is not already defined by a more specific layer, the header declares the lock API and installs these inline wrappers before continuing to `#include_next <host-config.h>`.

## Dependencies
- `libat_lock_1` and `libat_unlock_1`, implemented in `config/mingw/lock.c`.
- The downstream host-config chain for any remaining generic definitions.

## Integration Points
Generic fallback operations in files like `cas_n.c`, `load_n.c`, or `store_n.c` call `protect_start`/`protect_end` when no lock-free primitive exists. On MinGW, this header routes those calls to the Windows mutex-hash lock table.

## Risks
The protection granularity is only as good as the underlying lock implementation’s address hashing. This layer also assumes no more specialized protection mechanism has already defined `protect_start_end`; if include ordering changes, behavior could silently differ.

## Test/Build Signals
Windows-targeted builds should link cleanly only if `config/mingw/lock.c` is also present, making unresolved `libat_lock_1` symbols a useful integration signal. Runtime validation should focus on fallback atomic operations on overlapping addresses to confirm the protection wrappers serialize correctly.
