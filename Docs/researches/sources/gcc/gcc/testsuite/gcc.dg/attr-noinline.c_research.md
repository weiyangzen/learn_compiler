# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-noinline.c

## Purpose

This file is a compile-only regression test for GCC's `noinline` attribute enforcement. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `__attribute__`, `function_declaration_both_before`, `function_declaration_both_after`, `function_declaration_noinline_before`, `function_declaration_noinline_after`, `function_declaration_inline_noinline_before`, `function_declaration_inline_noinline_after`, `function_declaration_noinline_inline_before`, and 1 more.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: attributes `__noinline__`, driver options `-O2 -finline-functions -fno-ipa-icf`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `__attribute__`, `function_declaration_both_before`, `function_declaration_both_after`, `function_declaration_noinline_before`, `function_declaration_noinline_after`, `function_declaration_inline_noinline_before`, and 3 more. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -finline-functions -fno-ipa-icf`.

- Feature dependencies: attributes `__noinline__`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `noinline` attribute enforcement.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -finline-functions -fno-ipa-icf`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x9, `dg-message` x6, `dg-final` x9.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
