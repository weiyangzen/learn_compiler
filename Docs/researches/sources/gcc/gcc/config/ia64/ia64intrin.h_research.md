# Research: sources/gcc/gcc/config/ia64/ia64intrin.h

## Purpose
This header exists as a compatibility placeholder for IA-64 intrinsics. Its only content states that overloaded builtins moved into C++, so the C header no longer needs declarations.

## Important APIs/Data Structures
There are no active APIs, macros, typedefs, or declarations in the file. The substantive interface is the absence of declarations: users are expected to obtain intrinsic support from C++ builtin handling elsewhere in the IA-64 port.

## Control Flow
There is no executable or preprocessor control flow beyond the leading comment. Inclusion terminates immediately with no symbols emitted.

## Dependencies
The file depends conceptually on the rest of GCC having already migrated IA-64 overloaded builtins out of header-space and into compiler-managed builtin registration. It has no direct textual dependencies of its own.

## Integration Points
Its integration point is include-graph stability. Source that still includes `ia64intrin.h` keeps building, but the real behavior now comes from backend builtin registration rather than declarations in this header.

## Risks
The main risk is reader confusion: the filename suggests declarations should exist, but the contract is intentionally empty. Any out-of-tree code that relied on historical declarations would fail elsewhere because this file will not surface missing prototypes early.

## Test/Build Signals
Successful builds that include the header without needing declarations are the expected signal. Regressions would show up as missing intrinsic declarations or mismatches between builtin availability and language-mode handling, not as logic errors inside this file itself.
