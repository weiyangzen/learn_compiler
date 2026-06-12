# Research: sources/gcc/libgcc/config/c6x/lib1funcs.S

## Purpose
This assembly library collects low-level libgcc helper routines for the target in `sources/gcc/libgcc/config/c6x/lib1funcs.S`. The helpers cover compiler-emitted operations that are cheaper or only possible to express with hand-written assembly, such as integer div/mod, compare shims, special register save/restore code, or switch-table dispatch.

## Important APIs/Data Structures
Assembly/global entry points: __c6xabi_divi, __c6xabi_remi, __c6xabi_divremi, __c6xabi_divu, __c6xabi_divremu, __c6xabi_remu, __c6xabi_strasgi_64plus, __c6xabi_strasgi, __c6xabi_push_rts, __c6xabi_pop_rts, ... Notable macros/constants: MOD_OUTPUT_REG.

## Control Flow
The file is organized into preprocessor-selected entry points. Signed helpers normalize signs and delegate to unsigned division where possible, unsigned division/rem helpers run a leading-zero-based subtract/shift loop, memcpy-like string helpers stream aligned words, and save/restore stubs push or pop fixed register windows for the ABI.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
The libgcc build system slices the file into feature-specific objects using `L_*` preprocessor selections, so one source can back many different runtime entry points.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly.

## Test/Build Signals
Build signal: libgcc compiles this source multiple times with different `L_*` selectors, so a successful target build should materialize the expected subset of helper symbols.
