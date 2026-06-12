# Research: sources/gcc/gcc/config/arm/aarch-common.h

## Purpose
`aarch-common.h` provides small shared enums for ARM and AArch64 option parsing and return-address-signing policy.

## Important APIs/data structures
- `enum aarch_parse_opt_result` classifies parse outcomes for architecture, CPU, tune, and extension option parsers: success, missing argument, invalid feature, invalid argument, and duplicate feature.
- `enum aarch_function_type` describes `-msign-return-address` scope: no functions, non-leaf functions, or all functions.

## Control flow
- The file has no runtime logic, but its enums let parser and option-handling code communicate failure modes precisely instead of collapsing everything to a boolean.
- The return-signing enum is a compact policy channel between option parsing and later code-generation decisions.

## Dependencies
- Pure header content with no direct includes beyond its own include guard.
- Assumes surrounding target code uses the enum values consistently in diagnostics and policy checks.

## Integration points
- Shared by ARM and AArch64 option parsing code.
- Supports better diagnostics because callers can distinguish invalid syntax from duplicate or missing feature modifiers.
- Connects option parsing to branch-signing or PAC-related code that needs a normalized policy enum.

## Risks
- Small enums like these are easy to extend in one place and forget in switch statements elsewhere.
- Because the values are shared across two target families, semantic drift would affect both.

## Test/build signals
- Signals are mostly compile-time: switches over these enums should stay exhaustive.
- Option-parsing tests for `-march`, `-mcpu`, `-mtune`, extension modifiers, and sign-return-address policy indirectly validate correct use of these enums.
