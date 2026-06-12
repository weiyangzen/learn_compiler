# Research: sources/cmake/Utilities/cmlibuv/src/strtok.h

## Purpose
This header declares libuv’s internal tokenizer helper `uv__strtok()`. It is a thin declaration-only shim for code that needs re-entrant tokenization without using libc `strtok()`.

## Important APIs/Data Structures
- `char* uv__strtok(char* str, const char* sep, char** itr);`
- No structs or macros beyond the include guard.

## Control Flow
- The header contains no logic. It exposes the stateful `str` plus `itr` continuation contract that `strtok.c` implements.

## Dependencies
- None beyond standard C compilation; even `size_t` is not required here.

## Integration Points
- Included by `core.c` for `PATH` scanning and by `strtok.c` for the implementation itself.

## Risks
- The API is simple, but callers must remember that the tokenizer mutates the input string and that `itr` owns the continuation state.

## Test/Build Signals
- Very low build complexity; consistency with `strtok.c` is the only meaningful signal.
