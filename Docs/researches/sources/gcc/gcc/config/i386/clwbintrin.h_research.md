# Research: sources/gcc/gcc/config/i386/clwbintrin.h

## Purpose
Defines the intrinsic for the `CLWB` cache-line writeback instruction.

## Important APIs/Data Structures
- `_mm_clwb(void *)`
- Builtin `__builtin_ia32_clwb`
- Feature gate: `#pragma GCC target("clwb")`

## Control Flow
The file is a minimal conditional-target wrapper. It pushes the target if needed, declares one inline function, then pops the target state.

## Dependencies
Requires `<x86gprintrin.h>` and i386 backend builtin support for `clwb`.

## Integration Points
Relevant for persistent-memory code and cache-management libraries that want a portable intrinsic spelling. It lives in the same family as `clflushopt` and `cldemote`.

## Risks
Like other cache-management intrinsics, the wrapper itself does not enforce fencing or persistence sequencing. Callers can also pass arbitrary pointers even though the instruction operates on cache lines.

## Test/Build Signals
Useful signals are compile success under `-mclwb` and assembly inspection showing `clwb`. Negative tests can ensure direct inclusion rules still hold through `<x86gprintrin.h>`.
