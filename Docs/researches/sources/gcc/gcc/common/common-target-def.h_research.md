# Research: sources/gcc/gcc/common/common-target-def.h

## Purpose
This header is the thin glue layer that assembles GCC's common target-hook defaults. It does not define behavior itself; it pulls in the default hook bodies and macro helpers needed for `TARGETM_COMMON_INITIALIZER`.

## Important APIs/Data Structures
`TARGETM_COMMON_INITIALIZER` is the effective API surface exposed through the included hook-definition machinery. The file's important "data structures" are indirect: it includes `common/common-target-hooks-def.h`, `hooks.h`, and `common/common-targhooks.h`, which together provide default hook values and function declarations.

## Control Flow
There is no runtime control flow here. The file is entirely preprocessor-driven and exists so target-specific `*-common.cc` files can include one canonical default-initializer bundle before defining `targetm_common`.

## Dependencies
The header depends on the hook macro layer in `common-target-hooks-def.h`, generic hook helpers from `hooks.h`, and default common-target hook declarations from `common-targhooks.h`.

## Integration Points
Architecture-specific files such as `aarch64-common.cc`, `arm-common.cc`, and many smaller `*-common.cc` files include this header immediately before constructing `struct gcc_targetm_common targetm_common = TARGETM_COMMON_INITIALIZER;`.

## Risks
Because the file is pure include glue, its main risk is hidden macro coupling: changes in include order, missing declarations, or altered macro contracts in the included headers can silently break every target that relies on the shared initializer path.

## Test/Build Signals
This file provides compile-time integration only. The main signal is whether target common files can compile and instantiate `targetm_common` successfully.
