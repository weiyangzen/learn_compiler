# Research: sources/flex/src/flexdef.h

## Purpose
This header is the central internal definition hub for flex. It collects portability includes, translation macros, fundamental limits/constants, control bundles, and a large set of declarations/macros shared across scanner-generation modules.

## Important APIs/data structures
- Global constants for NFA/DFA/table sizing such as `INITIAL_MAX_DFAS`, `MAX_RULE`, `SYM_EPSILON`, `EOB_POSITION`, and compression tuning percentages.
- Translation macro `_()` and portability include logic.
- Core configuration structure `struct ctrl_bundle_t`.
- Numerous externally declared helpers and global state used across generation modules.

## Control flow
- No single runtime algorithm lives here, but this header shapes the behavior of most modules through macros and shared struct fields.
- Build-time branches select `config.h` versus `config_for_build.h`.

## Dependencies
- Depends on generated config headers, portability headers, regex, math, and shared integer typedefs from `flexint.h`.

## Integration points
- Included by nearly every internal flex source file in this subset.
- Supplies the common vocabulary used by `buf.c`, `ccl.c`, `dfa.c`, `ecs.c`, `filter.c`, and `gen.c`.

## Risks
- It centralizes a large amount of mutable global design state; small changes can ripple across many modules.
- Macro-heavy internals make reasoning and refactoring harder than with narrower interfaces.
- Some constants encode deep assumptions about rule counts, alphabet sizes, and table formats.

## Test/build signals
- The breadth of declarations and tuning constants marks this as the project’s internal ABI for generator modules.
- Explicit comments around limits and masks show historical constraints are still relevant and intentionally documented.
