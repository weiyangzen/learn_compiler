# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/def.h

## Purpose
This header is the shared test scaffold for the RVV VLS autovectorization suite. It defines the GNU vector typedef lattice and the macro families that each `.c` file expands into concrete fixed-length loops, conversions, shuffles, extracts, reductions, and masked operations.

## Important APIs/Data Structures
GNU vector typedefs such as `v4qi`, `v256si`, `v1024sf`, and related signed, unsigned, `_Float16`, `float`, and `double` variants define fixed-size vector ABI shapes with `vector_size(...)`. Macro families cover arithmetic (`DEF_OP_*`), compare-select min/max (`DEF_MINMAX_*`), conversions (`DEF_CONVERT`), extracts (`DEF_EXTRACT`), literal/vector construction (`DEF_INIT`), fused multiply-add variants, masked forms, widening forms, and shuffle helpers such as `DEF_CONSECUTIVE`. `exhaust_vector_regs()` is a helper inline asm clobber block that can force register pressure in tests that need it, although it is not used by every listed file.

## Control Flow
Most macros expand to a canonical single `for (int i = 0; i < NUM; ++i)` loop, keeping the source pattern intentionally simple so tree vectorization and RVV instruction selection are the only moving parts. Conditional macros preserve old destination elements when the mask is false, which is why the `.c` tests can scan for masked instructions without a following `vmerge`. The header also encodes several distinct dataflow shapes: widening dest/narrow source, vector-scalar and vector-immediate forms, builtin-call wrappers, and literal vector construction by direct GNU vector initialization.

## Dependencies
Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked.

## Integration Points
This header is the integration point between front-end GNU vector syntax and the RVV backend tests: every listed `.c` file includes it and specializes one or more macro families. Its macro naming convention mirrors RVV instruction families closely, which makes the surrounding tests easy to map from source shape to expected assembler mnemonic.

## Risks
A change in any macro body can silently affect dozens of tests at once, so edits here have broad blast radius across arithmetic, conversion, and masking coverage. The vector typedef lattice is exhaustive but repetitive; accidental type mismatches or copy/paste mistakes can skew a large slice of the testsuite. Many macros rely on noinline/noipa and on simple loop form; if those attributes are removed, higher-level optimizations may erase the source patterns the tests are meant to check.

## Test/Build Signals
The file participates in the DejaGNU compile-only flow but does not add extra assembler or dump assertions.
