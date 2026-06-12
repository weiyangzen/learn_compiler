# Research: sources/gcc/gcc/host-default.cc

## Purpose
Defines the global `host_hooks` instance for the default host configuration by applying the initializer macros from `hosthooks-def.h`.

## Important APIs/data structures
- `const struct host_hooks host_hooks = HOST_HOOKS_INITIALIZER;`

## Control flow
There is no runtime algorithm here. The translation unit just emits the concrete `host_hooks` object, binding whichever hook functions `HOST_HOOKS_INITIALIZER` selects based on compile-time macros such as `HAVE_MMAP_FILE`.

## Dependencies
- Includes `hosthooks.h` for the struct definition and `hosthooks-def.h` for the initializer macro.
- Also includes standard GCC config/system/coretypes headers.

## Integration points
- Provides the canonical `host_hooks` symbol declared in `hosthooks.h`.
- Used by host-side services such as PCH address selection/loading and extra signal setup.

## Risks
- Behavior is fully macro-driven; incorrect `HAVE_MMAP_FILE` or mismatched initializer ordering can silently wire the wrong host callbacks.
- The object must stay in sync with `struct host_hooks` field order.

## Test/build signals
- No direct tests.
- Link-time presence of `host_hooks` and successful compilation against the current `host_hooks` layout are the main signals.
