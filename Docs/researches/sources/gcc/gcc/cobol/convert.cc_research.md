# Research: sources/gcc/gcc/cobol/convert.cc

## Purpose
`convert.cc` provides a frontend-specific definition of GCC's generic `convert(tree, tree)` hook point, but deliberately leaves it unimplemented. The file exists to satisfy linker/build expectations for the COBOL frontend while documenting that the generic conversion path is not currently used.

## Important APIs/Data Structures
- `tree convert(tree type, tree expr)` is the only symbol defined here.
- The commented-out block preserves a prior generic implementation sketch using `fold_convert`, `convert_to_integer`, `convert_to_pointer`, `convert_to_real`, and `convert_to_complex`.

## Control Flow
All executable control flow leads directly to `gcc_unreachable()`. If the function is ever called at runtime, the compiler will ICE immediately in checking-style builds or terminate via unreachable handling.

## Dependencies
The file includes GCC tree and folding headers plus `convert.h`, which means it is expected to satisfy a generic middle-end symbol contract even though the frontend does not want the generic behavior today.

## Integration Points
This file is effectively a build-time compatibility shim between the COBOL frontend and GCC infrastructure that references `convert`. The surrounding frontend appears to rely on other explicit conversion paths instead.

## Risks
The obvious risk is latent usage: if a future GCC path or COBOL frontend feature starts calling `convert`, the failure will be immediate and non-recoverable. Because the old generic logic is commented out rather than removed conceptually, the file also advertises an unresolved design decision about what conversion semantics the frontend should support.

## Test/Build Signals
Current success means "the symbol links and is never reached." Any regression would show up as an ICE at the first unexpected conversion path, making runtime coverage of uncommon conversion scenarios the key signal.
