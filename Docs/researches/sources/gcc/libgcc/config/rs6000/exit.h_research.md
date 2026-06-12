# Research: sources/gcc/libgcc/config/rs6000/exit.h

## Purpose
Defines the rs6000/libgcc local exit-handler data structures and prototypes shared by `atexit`, `on_exit`, `__cxa_atexit`, and `__cxa_finalize`.

## Important APIs/data structures
- Declares the `ef_*` flavor enum.
- Defines `struct exit_function` and `struct exit_function_list`.
- Declares globals `__exit_funcs`, `__quick_exit_funcs`, `__new_exitfn_called`, and the registration/finalization APIs.

## Control flow
- No runtime logic; it is the type and prototype contract for the exit subsystem.

## Dependencies
- Includes `<stdbool.h>` and `<stdint.h>`.

## Integration points
- Shared by `atexit.c`, `on_exit.c`, `cxa_atexit.c`, and `cxa_finalize.c`.

## Risks
- Any layout change affects all exit-function registry users and must remain consistent with their atomic update logic.

## Test/build signals
- Build-time compatibility across all exit-related compilation units is the primary signal; runtime order/registration tests validate the structure contract indirectly.

