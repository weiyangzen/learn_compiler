# Research: sources/gcc/gcc/m2/mc-boot/GmcQuiet.cc

## Purpose
`GmcQuiet.cc` is a thin suppression layer over `GmcPrintf`. It preserves the same fixed-arity printing API but only forwards output when the global `quiet` option is disabled.

## Important APIs/Data Structures
- Public APIs: `mcQuiet_qprintf0..4`.
- It has no private state; all behavior is derived from `mcOptions_getQuiet`.

## Control Flow
Each wrapper copies its unbounded array arguments into local buffers, checks `mcOptions_getQuiet()`, and either calls the matching `mcPrintf_printf*` routine or returns without side effects. Initialization and finalization hooks exist but do nothing.

## Dependencies
It depends directly on `GmcOptions` for the quiet flag and on `GmcPrintf` for actual output formatting.

## Integration Points
Modules that want conditional progress output can depend on `GmcQuiet` instead of checking the option themselves. This keeps quiet-mode policy centralized while reusing the existing formatting implementation.

## Risks
The wrappers suppress all output uniformly, so callers must bypass this module for diagnostics that must always reach the user. The API duplicates `GmcPrintf` exactly, which adds maintenance overhead when new arities or formatting behaviors are introduced.

## Test/Build Signals
The generated `_M2_mcQuiet_init/_fini` hooks are present and empty. Useful validation is straightforward: run representative `qprintf*` calls with quiet on and off and confirm that only the non-quiet path emits bytes.
