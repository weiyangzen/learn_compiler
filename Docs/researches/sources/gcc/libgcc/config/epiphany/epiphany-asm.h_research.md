# Research: sources/gcc/libgcc/config/epiphany/epiphany-asm.h

## Purpose
This header centralizes Epiphany assembly support macros. It defines symbol naming, debug/type annotations, common temporary-register aliases, and helper macros used by the target's handwritten assembly routines.

## Important APIs/Data Structures
Notable macros/constants: CONCAT1(a,, CONCAT2(a,, STRINGIFY2(a,, STRINGIFY(a), SYM(x), FSTAB(X,T), FUNC(X), HIDDEN_FUNC(X), ENDFUNC0(X), ENDFUNC(X).

## Control Flow
This file is configuration-driven rather than execution-driven. Its control flow shows up indirectly when other libgcc sources include the header and expand the selected macros, aliases, or inline helpers.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
This file is included by other target libgcc sources rather than linked as an object on its own. Its integration point is the build configuration: when the corresponding target sources are compiled, the macros or inline helpers here change symbol names, data layout, arithmetic policy, or code-generation conventions.

## Risks
The main risk is architectural coupling: these target-specific helpers are small, but they encode assumptions that are hard to validate outside their intended backend/runtime combination.

## Test/Build Signals
There is no local self-test in the file; confidence comes from successful target-specific libgcc builds and whichever GCC runtime tests exercise the exported helper symbol(s).
