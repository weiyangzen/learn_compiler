# Research: sources/bison/lib/path-join.h

## Purpose
This header publishes the `xpath_join` helper used by Bison's internal library. Its purpose is to expose a small, allocation-owning path-join API with C and C++ compatibility guards.

## Important APIs/Data Structures
The important interface is the declaration of `xpath_join`, wrapped in `extern "C"` for C++ consumers and a conventional include guard `_PATH_JOIN_H`. The contract notes that `PATH2` may be null, empty, or absolute and that the function returns a freshly allocated filename.

## Control Flow
There is no runtime control flow in the header; it is purely an interface declaration and contract comment.

## Dependencies
It depends on the companion implementation `path-join.c` and on consumers honoring the returned-memory ownership convention. The C++ guard makes it usable from mixed-language code without symbol mangling issues.

## Integration Points
This header integrates with `path-join.c` and `lib/local.mk`, which place the helper into `libbison.a`. It is the stable interface boundary for internal code that wants pathname composition.

## Risks
The main risk is misusing ownership or assuming path normalization semantics beyond what the comment promises. The header itself is small and structurally low risk.

## Test/Build Signals
Build signals are successful inclusion by C or C++ code and successful linkage against `path-join.c` in the internal library. There are no standalone tests or generated artifacts.
