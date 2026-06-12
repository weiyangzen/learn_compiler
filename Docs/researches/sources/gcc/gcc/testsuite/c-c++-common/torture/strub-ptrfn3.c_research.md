# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/strub-ptrfn3.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets stack scrubbing (`strub`) semantics, usually by checking expansion, call shape, attribute propagation, or unsupported cases.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`.
- Attributes appear in the source, including `strub ("callable"`, `strub ("disabled"`, `strub ("internal"`, `strub ("at-calls"`, `strub`.

## Control Flow
- Local function flow summary: `__attribute__`: calls `bap`, `strub`, `d_p`. `__attribute__`: calls `baP`, `strub`, `d_fn_t`.

## Dependencies
- Target/harness gating appears via directives such as `dg-require-effective-target strub`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fstrub=relaxed -Wpedantic -fpermissive"`; `dg-prune-output "command-line option .-fpermissive."`; `dg-require-effective-target strub`; `dg-warning "not quite compatible" "" { xfail c++`; `dg-warning "not quite compatible" "" { xfail c++`; `dg-warning "not quite compatible" "" { xfail c++`; `dg-message "incompatible|invalid conversion"`; ....
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-warning "not quite compatible" "" { xfail c++`; `dg-warning "not quite compatible" "" { xfail c++`; `dg-warning "not quite compatible" "" { xfail c++`; `dg-message "incompatible|invalid conversion"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fstrub=relaxed -Wpedantic -fpermissive"`.
- Environment gating: `dg-require-effective-target strub`.
