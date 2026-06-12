# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-broadcast-pr87767-1.c

## Purpose
Compile-only regression test for `broadcast-pr87767` that ensures GCC accepts and lowers the source pattern without a past code-generation or middle-end failure.

## Important APIs/Data Structures
Important types/macros visible in this file: typedef int v4si  __attribute__ ((vector_size (16))), typedef int v8si  __attribute__ ((vector_size (32))), typedef long long v2di  __attribute__ ((vector_size (16))), typedef long long v4di  __attribute__ ((vector_size (32))). File-scope data used by the test: VTYPE						\, return a OP 101;				\.

## Control Flow
The file consists of a small number of direct function definitions whose bodies are intentionally simple so DejaGNU can validate code generation or a narrow regression condition.

## Dependencies
Target/build options are driven by DejaGNU directives such as `dg-options "-O2 -mavx2 -mno-avx512f" `.

## Integration Points
DejaGNU `dg-final` scans are part of the integration contract here: the file is not only compiled or run, it is also matched against expected assembler or tree-dump signatures.

## Risks
The test is sensitive to backend spelling and optimization details, so harmless instruction selection changes or dump-format churn can break it even when semantics stay correct.

## Test/Build Signals
- `dg-do compile `
- `dg-options "-O2 -mavx2 -mno-avx512f" `
