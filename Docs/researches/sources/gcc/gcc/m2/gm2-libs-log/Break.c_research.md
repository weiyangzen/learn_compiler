# Research: sources/gcc/gcc/m2/gm2-libs-log/Break.c

## Purpose
`Break` exists to break.c - access to the signal handler for catching control C.

## Important APIs/data structures
- Header surface: `stdio.h, stdarg.h, gm2-libs-host.h, stdlib.h, malloc.h, signal.h`.
- File-local data structures: `plist`.
- Exported or file-visible routines: `localHandler, Break_EnableBreak, Break_DisableBreak, Break_InstallBreak, Break_UnInstallBreak, Break_EnableBreak, Break_DisableBreak, Break_InstallBreak, ...`.
- `localHandler` branches on a small number of guard conditions.
- `Break_EnableBreak` updates signal-handler state.
- `Break_DisableBreak` updates signal-handler state.

## Control flow
- Translation unit order is ``localHandler`, `Break_EnableBreak`, `Break_DisableBreak`, `Break_InstallBreak`, `Break_UnInstallBreak`, `Break_EnableBreak`, ...`, which is also the main execution decomposition visible from this file.
- `localHandler`: branches on a small number of guard conditions.
- `Break_EnableBreak`: updates signal-handler state.
- `Break_DisableBreak`: updates signal-handler state.
- Remaining functions follow the same bridge-oriented pattern with direct libc or signal/runtime interactions rather than layered internal dispatch.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- C-level dependencies come from headers `stdio.h, stdarg.h, gm2-libs-host.h, stdlib.h, malloc.h, signal.h`.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `Break` integrates with the runtime/scheduler layer, so downstream code depends on it for process state, timing, termination, or signal-facing hooks.
- As a C translation unit, it is also an ABI bridge: Modula-2 definitions and the C object file must agree on names, calling conventions, and behavior.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.
- The C shim bypasses Modula-2 type checking at the implementation boundary, so signature drift or platform-specific signal/libc behavior can silently break callers.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- For C sources, the build signal is object-level: the file must compile into symbols that match the Modula-2-side declarations exactly.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
