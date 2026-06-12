# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access.c

## Purpose
This compile-only regression test checks that GCC rejects near-miss spellings of the `access` attribute modes instead of accepting them via a too-short string comparison. It directly targets PR 93640.

## Important APIs/Data Structures
- `Twelve declarations using `__attribute__((access(...)))` with intentionally misspelled mode names.`
- `Variants both with and without the positional pointer argument.`

## Control Flow
The file declares functions with invalid mode identifiers such as `read_onl`, `write_onl`, and `read_writ`, both bare and with an operand position. Each declaration is annotated with the exact `dg-error` expected during parsing/validation.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It exercises the attribute parser and validator in the C front end, specifically the mode-name recognition logic for `access`. The opening source comment frames the testcase as: PR c/93640 - The write_only and read_write attributes can be mistyped due to invalid strncmp size argument { dg-do compile } { dg-options "-Wall" }.

## Risks
Attribute parsing is message-sensitive and prone to off-by-one or prefix-matching bugs. Any future normalization of mode names could affect this test.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 12 expected error annotation(s).
