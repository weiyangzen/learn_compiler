# Research: sources/gcc/gcc/targhooks.h

## Purpose
`targhooks.h` declares the default implementations and helper stubs used to populate `targetm` when a backend does not override a hook. It is the public declaration side of GCC's target-hook fallback layer.

## Important APIs/data structures
- The file exports hundreds of `default_*` functions covering address legitimacy, calling conventions, varargs, register allocation, vectorization, OpenACC, libc capability queries, cost modeling, address spaces, PCH validation, speculation safety, and memory tagging.
- Helper stubs such as `hook_bool_CUMULATIVE_ARGS_false`, `hook_void_bitmap`, and `hook_invalid_arg_for_unprototyped_fn` provide simple return-value defaults for hook slots that only need a constant behavior.
- Signatures reference shared GCC types like `machine_mode`, `rtx`, `tree`, `function_arg_info`, `secondary_reload_info`, `HARD_REG_SET`, `vec_info`, `ao_ref`, and `store_fwd_info`, showing how widely the hook layer crosses subsystem boundaries.

## Control flow
This header contains declarations only. The operational flow is that `target-def.h` or backend initializers point hook slots at these functions, and later machine-independent passes call through `targetm` into the declared defaults or backend replacements.

## Dependencies
It depends on the type universe established by GCC core headers, especially `target.h`, RTL and tree types, register classes, vectorizer structures, OpenACC nodes, and option data. Some declarations intentionally live here rather than generic hook headers because they require target-specific call-state types.

## Integration points
Backends use these declarations when wiring `TARGET_INITIALIZER`, and `targhooks.cc` provides the definitions. Middle-end passes rely on the exact signatures here when querying target behavior for argument passing, optimization legality, diagnostics, builtins, and code generation strategy.

## Risks
The main risk is interface drift: if a hook signature changes here without a synchronized update in `targhooks.cc`, `target.def`, or backend overrides, the failure can range from compile errors to subtly wrong dispatch. The sheer breadth of declarations also makes accidental misuse of a semantically similar hook plausible.

## Test/build signals
Build success across all backends is the primary signal because nearly every compiler component includes these declarations indirectly. Regression coverage comes from whatever subsystem exercises each hook family, such as vectorizer tests, calling-convention tests, warning tests, and backend bootstrap runs.
