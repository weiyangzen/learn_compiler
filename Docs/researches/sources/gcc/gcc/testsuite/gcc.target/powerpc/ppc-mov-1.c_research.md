# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-mov-1.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-mov-1.c`. It specifically probes assembler patterns such as `lfd \(f?\[0-9\]+\),\[^\n\r\]*\[\n\r\]+\[ \t]*fmr f?1,\\1\[\n\r\]+\[ \t]*blr`. The file centers on `__floor`.

## Important APIs/Data Structures
Defines entry points/helpers: `__floor`. References external declarations: `__attribute__`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Compilation depends on options such as `-O2`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `lfd \(f?\[0-9\]+\),\[^\n\r\]*\[\n\r\]+\[ \t]*fmr f?1,\\1\[\n\r\]+\[ \t]*blr`. The directives pin optimization/subtarget options to make codegen reproducible: `-O2`.
