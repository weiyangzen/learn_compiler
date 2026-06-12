# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-externally-visible-1.c

## Purpose

This file is a compile-only regression test for GCC's `externally_visible` attribute effects on symbol visibility. Its observable result is encoded in post-compilation dump or assembler scans rather than in source-level output.

## Important APIs/Data Structures

- Functions and entry points: `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `main`.

- Important data structures and declarations: top-level objects `char *bar1`, `extern char *bar3`, `char *bar5`, `char *bar6`.

- Compiler-facing APIs/features: attributes `externally_visible`, driver options `-O3 -fwhole-program`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, and 1 more. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O3 -fwhole-program`.

- Feature dependencies: attributes `externally_visible`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `externally_visible` attribute effects on symbol visibility.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O3 -fwhole-program`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x12.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
