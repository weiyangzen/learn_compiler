# Research: sources/gcc/gcc/config/avr/avr-c.cc

## Purpose
This file implements AVR-specific C/C++ front-end support. It handles builtin availability checks, overloaded builtin resolution for fixed-point operations, target pragma/address-space registration, and emission of AVR preprocessor builtins derived from target/device state.

## Important APIs/data structures
- `enum avr_builtin_id`, generated from `builtins.def`.
- `avr_builtin_supported_p(location_t, avr_builtin_id)`
- `avr_resolve_overloaded_builtin(location_t, tree, void *, bool)`
- `avr_register_target_pragmas(void)`
- `avr_toupper(char *, const char *)`
- `avr_cpu_cpp_builtins(cpp_reader *pfile)`

## Control flow
- `avr_builtin_supported_p` rejects GNU-C-only builtins in non-C mode and rejects named-address-space builtins on reduced Tiny devices.
- `avr_resolve_overloaded_builtin` switches on the builtin ID, validates arity and argument types, maps generic fixed-point overloaded names like `absfx`, `roundfx`, and `countlsfx` to concrete target builtin IDs by `TYPE_MODE`, and returns a constructed call tree.
- `avr_register_target_pragmas` registers all AVR address spaces and installs the overloaded builtin resolver into `targetm`.
- `avr_cpu_cpp_builtins` emits a large set of predefined macros based on `avr_arch`, device features, configure-time options, double/long-double choices, and address-space support.

## Dependencies
- Front-end and target headers: `target.h`, `c-family/c-common.h`, `langhooks.h`, `tm_p.h`, `stor-layout.h`, `memmodel.h`.
- AVR backend globals and tables such as `avr_addrspace`, `avr_arch`, and many `AVR_HAVE_*` predicates defined elsewhere.
- Generated builtin IDs from `builtins.def`.

## Integration points
- Hooks directly into GCC front-end machinery through `targetm.resolve_overloaded_builtin` and target pragma registration.
- Bridges backend architectural state into user-visible predefined macros such as `__AVR_ARCH__`, `__AVR_HAVE_*`, `__DEFAULT_DOUBLE__`, and `__WITH_DOUBLE_COMPARISON__`.
- Enforces frontend language restrictions for AVR-specific builtins.

## Risks
- The overloaded builtin resolver is mode-heavy and easy to desynchronize from builtin definitions or fixed-point mode support.
- Many preprocessor defines are gated by configure-time macros; stale assumptions between `config.gcc` and this file trigger the deliberate `#error` checks.
- Tiny-device and language-mode restrictions can regress silently if new builtins are added without updating `avr_builtin_supported_p`.

## Test/build signals
- Front-end tests for builtin overload resolution and diagnostics are the main validation path.
- Preprocessor builtin tests should cover representative AVR devices, Tiny variants, and configure-time double/long-double combinations.
- Successful registration of address spaces and target hooks is indirectly covered by language tests using AVR named address spaces.
