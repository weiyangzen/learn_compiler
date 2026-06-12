# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spellcheck-options-1.c

## Purpose
This compile-only diagnostics test verifies that GCC suggests `haswell` when the user misspells `-march=haswell` as `-march=hasvel`.

## Important APIs/Data Structures
There is no executable code. The important interface is the command-line option parser and the DejaGnu directives `dg-error` and `dg-message`.

## Control Flow
The compiler is invoked with `-march=hasvel`. The test expects one hard error about the bad value and one follow-up message listing valid arguments and suggesting `haswell`.

## Dependencies
It depends on GCC's x86 option validation and spellchecking machinery.

## Integration Points
This file is part of a small diagnostics suite covering misspelled option values and attribute arguments for the i386 backend.

## Risks
The test is wording-sensitive. Changes to diagnostic phrasing or the valid-arguments list formatting can break it even if the spellcheck feature still works.

## Test/Build Signals
Success is compilation failure with the exact expected error and hint messages at line 0.
