# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spellcheck-options-2.c

## Purpose
This diagnostics test is the `-mtune` counterpart to `spellcheck-options-1.c`, checking that GCC suggests `haswell` for `-mtune=hasvel`.

## Important APIs/Data Structures
There is no source-level logic; the relevant mechanisms are the x86 option parser and DejaGnu expected diagnostics.

## Control Flow
Compilation is attempted with `-mtune=hasvel`. The test expects a bad-value error and a hint message containing `did you mean 'haswell'?`.

## Dependencies
It depends on GCC's tuning-option validator and its spellchecking support.

## Integration Points
Together with the `-march` test, it ensures both architecture-selection and tuning-selection options share the same suggestion behavior.

## Risks
As with other diagnostics tests, any wording drift can require test updates. It proves user-facing diagnostics, not backend semantics.

## Test/Build Signals
Success is the presence of the specified compile-time error and suggestion messages.
