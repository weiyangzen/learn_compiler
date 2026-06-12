# Research: sources/bison/lib/get-errno.c

## Purpose
This tiny C source wraps direct access to `errno` behind two functions. Its purpose is namespace hygiene for code that needs to read or set `errno` without including `<errno.h>` directly.

## Important APIs/Data Structures
The file exports exactly two APIs: `int get_errno(void)` and `void set_errno(int)`. There are no internal data structures beyond the process-global `errno` object provided by the C library.

## Control Flow
Control flow is trivial: `get_errno` returns the current `errno` value and `set_errno` assigns a new one. There is no branching or error handling inside the wrapper itself.

## Dependencies
It depends on `<errno.h>`, the local header `get-errno.h`, and the build's `config.h`. The wrapper is meaningful only in codebases where including `<errno.h>` directly can create macro-name collisions.

## Integration Points
This source integrates with `sources/bison/lib/get-errno.h` and is added to `libbison.a` by `sources/bison/lib/local.mk`. Other internal library code can depend on it to avoid importing the full `errno` namespace.

## Risks
The only real risk is overestimating its scope: it protects against header namespace pollution, not against threading or platform semantics of `errno` itself. Because the functions are so small, misuse is more likely than implementation bugs.

## Test/Build Signals
Build signals are simply successful compilation into the internal library and matching declarations in the header. There are no standalone tests or runtime side effects beyond ordinary `errno` reads/writes.
