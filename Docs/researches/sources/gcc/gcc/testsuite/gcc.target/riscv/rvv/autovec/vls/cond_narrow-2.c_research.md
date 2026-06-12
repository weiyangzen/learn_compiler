# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/cond_narrow-2.c

## Purpose
This file is a compile-only GCC target test for masked RVV autovectorization in VLS mode. It expands one operation family across many fixed-length vector modes and then asserts that GCC emits the expected masked RVV instruction sequence without redundant merge or CSR traffic.

## Important APIs/Data Structures
Primary local API surface is the macro family `DEF_COND_NARROW_TRUNC_XREG` (18 instantiations). Important data structures are the fixed-length vector mode names and the source/destination type pairs encoded directly in each macro invocation key backend APIs from the test perspective are the RVV mnemonics matched by the scan directives, especially `vnsra.wx v<vreg>, v<vreg>, <xreg>, v0.t`, `vnsrl.wx v<vreg>, v<vreg>, <xreg>, v0.t`.
 Local code is macro-driven: `DEF_COND_NARROW_TRUNC_XREG` x18. Representative definitions start with `DEF_COND_NARROW_TRUNC_XREG (hi, si, int16_t, 4)`. The definitions are organized as narrowing/truncation cases over multiple source widths so the backend has to select RVV narrowing instructions instead of scalar fallback.

## Control Flow
Local control flow is entirely declarative: macro invocations in the translation unit generate the test kernels, DejaGnu compiles them with the listed flags, and the `dg-final` scans validate the optimized result. The repeated tree-dump negative checks guard against degenerate scalarized or tuple-expanded forms surviving in the optimized dump, while the assembly scans confirm masked RVV lowering.

## Dependencies
Preprocessor dependency: `#include "def.h"`. Compile-time dependencies: RV64/RVV ISA string `rv64gcv_zvl4096b`, ABI `lp64d`, LMUL cap `m8`, optimized tree dump generation for post-pass assertions. Test harness dependency: GCC DejaGnu `dg-do`, `dg-options`, and `dg-final` directives must be understood by the testsuite driver.

## Integration Points
The file integrates with the RVV VLS autovectorization regression suite by adding one operation family to the matrix of type/width combinations. Its macro-generated kernels exercise front-end pattern formation, middle-end vectorization/if-conversion, and RISC-V backend selection for masked vector instructions in one compile-only test.

## Risks
Exact mnemonic counts make the test brittle against backend refactors that preserve semantics but alter instruction selection or fusion granularity. The macro-driven structure keeps coverage broad but can hide which specific type/width combination regressed unless the failing scan is correlated back to the expansion set. The tree-dump negative checks rely on dump formatting remaining stable enough for those string absences to stay meaningful across optimizer changes.

## Test/Build Signals
Build signal: the file is compile-only (`dg-do compile`), so success means GCC accepts the source under the RVV target flags and produces assembly. Assembly signal: expected patterns include `vnsra.wx v<vreg>, v<vreg>, <xreg>, v0.t` x9, `vnsrl.wx v<vreg>, v<vreg>, <xreg>, v0.t` x9. Negative assembly signal: absence of `csrr`, absence of `vmerge`. Optimizer signal: the test also requires the optimized dump to avoid repeated tuple-like markers such as `1,1 in optimized dump`, `2,2 in optimized dump`, `4,4 in optimized dump`, `16,16 in optimized dump` and others.
