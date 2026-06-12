# Research: sources/gcc/gcc/d/d-target.h

## Purpose
This header materializes the D target hook structure from `d-target.def` and exposes the small public API the D front end uses to register target-info handlers and predefined version identifiers.

## Important APIs/data structures
- Macro expansion of `d-target.def` into `struct gcc_targetdm`.
- `extern struct gcc_targetdm targetdm`: the global target hook instance.
- `struct d_target_info_spec`: `{ const char *name; tree (*handler)(); }` describing `__traits(getTargetInfo)` keys.
- `d_add_builtin_version(const char *)`
- `d_add_target_info_handlers(const d_target_info_spec *)`

## Control flow
The header itself is declarative. Its main compile-time role is to convert hook definitions into concrete structure members, with `DEFHOOKPOD` producing fields and `DEFHOOK` producing function pointers.

## Dependencies
- Depends on `d-target.def` and the macro protocol established before inclusion.
- Uses GCC `tree` in `d_target_info_spec`.

## Integration points
- `d-target.cc` uses `targetdm` and `d_target_info_spec` directly.
- Target back ends populate `targetdm` and can call `d_add_builtin_version` or `d_add_target_info_handlers` from hook implementations.

## Risks
- Macro-driven headers are fragile to include-context mistakes; redefining `DEFHOOK*` incorrectly changes the generated structure.
- `d_target_info_spec` assumes handlers return constant trees; consumers must honor that convention.

## Test/build signals
- The build signal is successful hook-structure generation and type checking.
- Behavioral signals show up when `targetdm` hooks are invoked during target initialization and traits handling.
