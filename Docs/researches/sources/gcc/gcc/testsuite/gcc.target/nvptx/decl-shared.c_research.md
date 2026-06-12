# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/decl-shared.c

## Purpose
This NVPTX testsuite file targets target backend code generation. The active entry points are `use`.

## Important APIs/Data Structures
Defined functions: `use`. Attributes explicitly exercised include `shared`, `used`, `common`, `nocommon`. Representative backend artifacts include `[r ][ ]*.shared [^,r ]*v_internal`, `[r ][ ]*.weak .shared [^,r ]*v_common`, `[r ][ ]*.visible .shared [^,r ]*v_extdef`, `[r ][ ]*.extern .shared [^,r ]*v_extdecl`.

## Control Flow
`use` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through assembler-visible patterns such as `[r ][ ]*.shared [^,r ]*v_internal`, `[r ][ ]*.weak .shared [^,r ]*v_common`, `[r ][ ]*.visible .shared [^,r ]*v_extdef` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Final checks: `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.shared \[^,\r\n\]*v_internal" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.weak .shared \[^,\r\n\]*v_common" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.visible .shared \[^,\r\n\]*v_extdef" } }`, `{ dg-final { scan-assembler "\[\r\n\]\[\t \]*.extern .shared \[^,\r\n\]*v_extdecl" } }`.
