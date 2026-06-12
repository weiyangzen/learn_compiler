# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spellcheck-options-5.c

## Purpose
This compile-only Linux/GNU diagnostics test checks spellchecking for a full unrecognized command-line option, requiring GCC to suggest `-mandroid` when given `-mandroidX`.

## Important APIs/Data Structures
There is no executable code. The only relevant interface is the global command-line option recognizer and its suggestion mechanism.

## Control Flow
Compilation is invoked with an unsupported option. The test expects a single error containing `did you mean '-mandroid'`.

## Dependencies
It depends on platform-restricted option availability for GNU/Linux-family targets and on GCC's general option-name suggestion logic.

## Integration Points
This complements the value-spellcheck tests by covering whole-option-name correction rather than bad arguments to a known option.

## Risks
Target restriction matters because `-mandroid` is not uniformly available. The test is also wording-sensitive like the other diagnostics cases.

## Test/Build Signals
Success is compile-time rejection of `-mandroidX` with the expected suggestion to use `-mandroid`.
