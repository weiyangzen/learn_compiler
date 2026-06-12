# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spellcheck-options-4.c

## Purpose
This compile-only test verifies spellchecking for the `target("arch=...")` function attribute rather than for a command-line switch.

## Important APIs/Data Structures
The only code artifact is `void foo(void)` with `__attribute__((target("arch=hasvel")))`. The important machinery is attribute parsing and suggestion generation.

## Control Flow
During parsing of the attribute on `foo`, GCC should emit an error about the bad `arch` value and a follow-up message suggesting `haswell`. The `dg-message` directive is anchored to the attribute line.

## Dependencies
It depends on x86 target-attribute validation and the same spellcheck infrastructure used for command-line options.

## Integration Points
This test ensures the suggestion behavior is consistent across two user entry points: command-line switches and per-function attributes.

## Risks
Attribute diagnostic formatting is especially syntax-sensitive because quoted strings and escaped punctuation appear in the expected message. Minor wording changes will require test maintenance.

## Test/Build Signals
Success is the expected compile-time error and suggestion on the attribute line.
