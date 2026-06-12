# Research: sources/distcc/src/dotd.h

## Purpose
`dotd.h` declares the dependency-file helpers implemented in `dotd.c`.

## Important APIs/Data Structures
- `dcc_cleanup_dotd(...)`: declaration for rewriting server-generated `.d` files into client-local form.
- `dcc_get_dotd_info(...)`: declaration for extracting dependency-output expectations from argv and environment state.

## Control Flow
The header contains no runtime logic; it defines the interface used by client-side compile orchestration and related code.

## Dependencies
The declarations assume `char **` argument-vector conventions already used across distcc. No extra types beyond standard pointers are required.

## Integration Points
`compile.c` includes this header to decide whether a remote compile should expect and retrieve a `.d` file and, if needed, how to post-process it.

## Risks
The interface is small but semantically dense: callers need to understand the ownership of returned strings and the meaning of `needs_dotd` versus `sets_dotd_target`. Misuse would likely surface only through incorrect dependency-file handling at runtime.

## Test/Build Signals
Build signal is straightforward compilation of callers. Functional signals come from end-to-end distributed builds that generate dependency files and still satisfy local build tools.
