# Research: sources/gcc/libgcc/config/cris/mulsi3.S

## Purpose
This assembly file implements CRIS 32-bit multiplication, with architecture-version-dependent fast paths. Older cores synthesize the product from `mstep` sequences and operand-size checks; newer cores use the dedicated multiply instruction directly.

## Important APIs/Data Structures
Assembly/global entry points: ___Mul.

## Control Flow
Newer CRIS cores take the one-instruction `mulu.d` path. Older cores first inspect operand sizes to select a cheaper partial-product strategy, then execute one or more long `mstep` sequences to synthesize the required low 32-bit product and combine partial terms before returning.

## Dependencies
The file is largely self-contained and depends mainly on the target assembler/compiler, the libgcc build macros that select it, and the target ABI itself.

## Integration Points
The libgcc build system slices the file into feature-specific objects using `L_*` preprocessor selections, so one source can back many different runtime entry points.

## Risks
Handwritten assembly is tightly coupled to calling convention, register allocation rules, and instruction semantics; silent ABI drift would break it badly. Arithmetic helpers must handle divide-by-zero policy, sign restoration, and top-bit overflow cases exactly as the backend expects, or generated code will misbehave on edge inputs.

## Test/Build Signals
Build signal: libgcc compiles this source multiple times with different `L_*` selectors, so a successful target build should materialize the expected subset of helper symbols.
