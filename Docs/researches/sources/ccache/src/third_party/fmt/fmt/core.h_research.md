# Research: sources/ccache/src/third_party/fmt/fmt/core.h

## Purpose
This file is a compatibility shim. It exists to preserve the historical `fmt/core.h` include path while redirecting consumers to `format.h`.

## Important APIs/Data Structures
- There are no APIs or data structures defined here.
- The entire implementation is:
  - a comment marking the file as compatibility-only and potentially removable
  - `#include "format.h"`

## Control Flow
Preprocessor-only flow:
1. The file is included by consumer code.
2. It immediately includes `format.h`.

There is no runtime behavior and no compile-time branching in this file.

## Dependencies
- Hard dependency on `format.h`, which is not defined in this file.
- The comments also reference `fmt/base.h` as the preferred alternative when `fmt::format` is not needed.

## Integration Points
- Existing code that still includes `fmt/core.h` continues to compile without changing include directives.
- This file bridges older consumer expectations to the current header layout.
- It indirectly exposes whatever `format.h` exports, but contributes no unique behavior itself.

## Risks
- Because it adds no independent API, its only value is include-path compatibility; if removed, downstream includes must be updated.
- Any consumer expecting `core.h` to remain stable long term is on a deprecation path, as the file comment explicitly says it may be removed in future versions.
- Since this report is constrained to this file alone, the actual formatting API reachable through `format.h` is outside the visible scope here.

## Test/Build Signals
- Build signal is purely include compatibility: successful compilation of code including `fmt/core.h` is the only meaningful check this file suggests.
- No tests, symbols, or link-time artifacts originate from this file itself.
