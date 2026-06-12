# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/undef-bool-2.c

## Purpose
Acts as a undefined-bool lowering regression test for `undef-bool-2.c`, with the source comment emphasizing: Test to ensure that "bool" gets undef'd in xmmintrin.h when.

## Important APIs/Data Structures
Notable file-scope data: `return x == 2;` Headers directly named by the file: `xmmintrin.h`.

## Control Flow
The control flow is intentionally shallow so that a single code pattern reaches the targeted GCC optimization or backend expansion path.

## Dependencies
Source-level dependencies come from `xmmintrin.h`. DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-O2 -std=c11 -DNO_WARN_X86_INTRINSICS -mvsx" `; `dg-require-effective-target lp64 `; `dg-require-effective-target powerpc_vsx `; `dg-error "unknown type name 'bool'" `.

## Integration Points
The file integrates mainly as a single-purpose testsuite input consumed by GCC and the DejaGnu harness.

## Risks
Error-message matching is sensitive to diagnostic wording, not just rejection behavior.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target lp64 `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-O2 -std=c11 -DNO_WARN_X86_INTRINSICS -mvsx" `. For negative tests, the expected signal is compilation failure with the annotated diagnostic text.
