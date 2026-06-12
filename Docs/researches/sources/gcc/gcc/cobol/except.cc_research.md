# Research: sources/gcc/gcc/cobol/except.cc

## Purpose
`except.cc` implements COBOL exception metadata lookup, enabled-exception set maintenance, and declarative exception-dispatch code generation. It connects parsed exception names and `>>TURN` directives to runtime state and generated control flow.

## Important APIs/Data Structures
- `ec_type_str`, `ec_type_disposition`, `ec_type_of`, and the private `ec_type_descr` expose name/disposition lookup over `__gg__exception_table`.
- `cbl_enabled_exceptions_t::dump`, `status`, `encode`, `turn_on_off`, and `match` manage the active exception policy set.
- `declarative_runtime_match` emits code that dispatches to matching declarative sections when an exception has been raised.
- `sort_supers_last` helps order declaratives by program/section relationship.

## Control Flow
The core state transition lives in `cbl_enabled_exceptions_t::turn_on_off`. It normalizes level-1/2/3 exception semantics, applies file-qualified and global enables/disables, and uses a small RAII helper to rebuild parser-visible encoded exception state on exit. `declarative_runtime_match` then emits runtime IF logic: if the current exception code is nonzero, ask the runtime which declarative section matches, compare that result against each declarative's section index, perform the section, and jump to the supplied leave label.

## Dependencies
The file depends on `libgcobol` exception tables and runtime helpers, frontend symbol and label abstractions, parser code-generation helpers such as `parser_match_exception` and `parser_perform`, and debug utilities like `dbgmsg`/`gg_printf`.

## Integration Points
`cdf.y` builds `exception_turn_t` objects and commits them through `apply_cdf_turn`, which ultimately reaches `turn_on_off`. Generated procedure code later relies on `declarative_runtime_match` to honor those enabled-exception settings at runtime.

## Risks
The exception-level semantics are subtle: disabling a higher-level exception may require removing or preserving lower-level overrides depending on file scope and existing entries. The RAII update pattern means any future early return path must still preserve parser-state synchronization. Because this file coordinates parser state, runtime matching, and symbol indices, off-by-one or ordering bugs could misroute declaratives silently.

## Test/Build Signals
Signals include correct `>>TURN` behavior across level-1/2/3 exceptions, file-qualified exception handling, stable encoded status words, and runtime execution of the expected declarative section. `GCOBOL_SHOW` and `GCOBOL_TRACE` provide built-in debugging visibility during such tests.
