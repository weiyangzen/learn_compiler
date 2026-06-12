# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/callabi/leaf-2.c

## Purpose
- Compile-only regression test that checks whether an `ms_abi` leaf function can be emitted without unnecessary stack-pointer traffic under SysV compilation mode.

## Important APIs/Data Structures
- The only exported API is `foo`, annotated `__attribute__((ms_abi))` so the compiler must lower the function using Microsoft x64 rules while the file is compiled with SysV defaults.
- Notable entry points in this file: `foo`.

## Control Flow
- There is a single leaf function body with no calls. The DejaGnu post-pass scans the generated assembly to ensure the compiler did not materialize unnecessary `%rsp` adjustments.

## Dependencies
- Build/run behavior is governed by embedded DejaGnu directives: /* { dg-do compile } */; /* { dg-options "-O2 -fno-tree-vectorize -mabi=sysv -fno-shrink-wrap-separate -fomit-frame-pointer" } */; /* { dg-final { scan-assembler-not "%rsp" } } */.

## Integration Points
- This file integrates with DejaGnu as either a compile-only or run-time regression. In multi-file cases the `dg-additional-sources` directives define the link-time composition explicitly.

## Risks
- The `%rsp` scan is intentionally narrow; backend changes that still preserve leaf semantics but rename or reshuffle assembly could change the textual signal.

## Test/Build Signals
- Embedded DejaGnu directives define the build signal: /* { dg-do compile } */; /* { dg-options "-O2 -fno-tree-vectorize -mabi=sysv -fno-shrink-wrap-separate -fomit-frame-pointer" } */; /* { dg-final { scan-assembler-not "%rsp" } } */.
