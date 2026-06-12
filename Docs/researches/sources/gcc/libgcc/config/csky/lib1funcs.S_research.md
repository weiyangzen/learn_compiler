# Research: sources/gcc/libgcc/config/csky/lib1funcs.S

## Purpose
This assembly library collects low-level libgcc helper routines for the target in `sources/gcc/libgcc/config/csky/lib1funcs.S`. The helpers cover compiler-emitted operations that are cheaper or only possible to express with hand-written assembly, such as integer div/mod, compare shims, special register save/restore code, or switch-table dispatch.

## Important APIs/Data Structures
Assembly/global entry points: SYM, udiv32, udivsi3, urem32, umodsi3, div32, divsi3, rem32, modsi3, unordsf2, ... Assembly macros: FUNC_START, FUNC_END, FF1_M, LSLC_M, ABS_M, LDBS_M, LDHS_M, COMPARE_DF_JUMP, COMPARE_SF_JUMP. Notable macros/constants: CONCAT1(a,, CONCAT2(a,, SYM(x), xl, xh, yl, yh, TYPE(x), SIZE(x).

## Control Flow
The file groups routines by feature: div/mod helpers run bit-serial quotient formation using sentinel bits and emulated instructions where required; unordered float checks inspect exponent/fraction fields directly; switch-table helpers compute PC-relative jump offsets from byte/halfword/word tables; and compare stubs jump straight into the canonical `cmp{d,s}f2` entry points.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
The libgcc build system slices the file into feature-specific objects using `L_*` preprocessor selections, so one source can back many different runtime entry points.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly.

## Test/Build Signals
Build signal: libgcc compiles this source multiple times with different `L_*` selectors, so a successful target build should materialize the expected subset of helper symbols.
