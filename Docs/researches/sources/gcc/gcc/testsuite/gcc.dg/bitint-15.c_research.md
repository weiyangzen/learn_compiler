# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-15.c

## Purpose
GNU23 variant of the enum test in `bitint-14.c`. It still rejects `_BitInt` enum underlying types, but captures the GNU-mode warning/error split for huge enumerators.

## Important APIs/Data Structures
Uses the same enum set as `bitint-14.c`: invalid `_BitInt` bases in `A` and `B`, and very large enumerators in `D`.

## Control Flow
Declarations only; all observable behavior is diagnostic-driven.

## Dependencies
Requires `bitint575` and `-std=gnu23`.

## Integration Points
Covers GNU language-mode differences in enum overflow diagnostics while preserving the rule that `_BitInt` is not a valid enum underlying type.

## Risks
Language-mode-specific diagnostic logic is easy to perturb during frontend changes. This file keeps the GNU23 behavior pinned down separately from strict C23.

## Test/Build Signals
Compile-only signal, expecting hard errors for the invalid bases and overflow-related diagnostics for the giant enumerators.
