# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/regs-arg-size.c

Context note: /* { dg-skip-if "exceeds eBPF stack limit" { bpf-*-* } } */ /* { dg-additional-options "-fpermissive" } */

## Purpose
This file is a GCC c-torture compile-only regression test. It keeps a minimized reproducer around `__strftime` so the testsuite can re-check a compiler edge case involving DejaGnu directives that constrain targets or add compiler options. The file is intentionally self-contained and exists to exercise parser, optimizer, RTL expansion, or code-generation paths rather than to implement reusable program logic.

## Important APIs/Data Structures
Named functions under test: `__strftime`. Typedef surface includes `size_t`, `wchar_t`. User-defined aggregates mentioned in the file: `tm`. 1 file-scope declarations are present; representative entries include `int foo;`. Harness-facing metadata: `dg-skip-if` (exceeds eBPF stack limit), `dg-additional-options` (-fpermissive).

## Control Flow
There is no runtime oracle requirement; successful compilation itself is the primary pass condition. Within the reproducer, GCC is forced through 3 branch point(s); control concentrated in `__strftime`. That keeps the interesting expression graph alive long enough for front-end lowering and later optimization/codegen stages to encounter the original bug shape.

## Dependencies
It avoids external project-local dependencies and relies almost entirely on the compiler plus any implicit libc declarations tolerated by the selected dialect. DejaGnu metadata also makes the test dependent on target filtering or option injection from the testsuite harness.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles this file under the `gcc.c-torture` rules. Target selectors and `dg-*` options feed directly into the harness command line and determine where the test is expected to run. Compile-only cases integrate at the compiler boundary: they are valuable when a bug would previously crash GCC, ICE, warn incorrectly, or mis-handle legalization before link/run.

## Risks
Because this is compile-only, it does not prove runtime correctness; it only guards against regressions visible during compilation. Some reduced reproducers rely on undeclared library calls, which is acceptable for historical GCC stress tests but less portable across stricter modes. Harness options and skip rules can hide failures on unsupported targets, so interpretation depends on the exact test matrix.

## Test/Build Signals
Primary signal: GCC must accept the translation unit without an internal compiler error or incorrect compile-time failure. Additional build signals come from DejaGnu directives that inject flags or skip unsupported targets.
