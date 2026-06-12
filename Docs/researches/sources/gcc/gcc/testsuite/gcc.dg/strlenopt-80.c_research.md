# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-80.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`. Source comments document expected transform boundaries such as Verify the lower bound of the resulting strlen range.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
The file is mostly declarative and does not introduce a substantial new function body set. Important storage shapes are fixed-size character arrays; the file declares 2 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `memcpy`. Relevant macros: `CHAR_BIT`, `SIZE_MAX`, `LEN_MAX`, `CONCAT`, `CAT`, `MIN_MAX`, `MIN`.

## Control Flow
The file is declarative and exists to alter preprocessing or dump expectations rather than to add a new control-flow body. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as Verify the lower bound of the resulting strlen range..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Target/build qualifiers: `{ dg-do compile { target { { aarch64*-*-* i?86-*-* x86_64-*-* } || { { powerpc*-*-* } && lp64 } } } }`; `{ dg-additional-options "-msse2" { target i?86-*-* x86_64-*-* } } */`; `{ dg-additional-options "-mno-strict-align" { target opt_mstrict_align } }  */`. Verification directives: expects `failure_on_line \\(` 0 time(s) in `optimized`.
