# Research: sources/bison/examples/c/glr/Makefile

## Purpose
This standalone Makefile builds the C GLR `c++-types` example from its grammar. It demonstrates the direct Bison invocation for a GLR parser and produces graph/report artifacts alongside the executable.

## Important APIs/Data Structures
Important interfaces are `BASE`, `BISON`, the `%.y -> %.c/%.h/.xml/.gv` rule, the final link target, and `CLEANFILES`. The generated parser is treated as the single compilation unit for the example binary.

## Control Flow
A build runs Bison with `--header --graph`, compiles the generated `c++-types.c`, links the executable, and optionally runs it through the `run` target. `clean` removes parser outputs, reports, and the executable.

## Dependencies
It depends on GNU Make, a C compiler, and a Bison binary capable of emitting GLR parser code for the example grammar. Because only one object is linked, all helper code must be inside the grammar file itself.

## Integration Points
This Makefile corresponds to `sources/bison/examples/c/glr/local.mk` in the full build and to `c++-types.y` for the actual parser logic. It provides the small reproducible command sequence for users exploring GLR behavior.

## Risks
The simplicity of the recipe means any future auxiliary source or header requirements would need manual updates. The directory name can also be confusing because the grammar models C++ syntax but the generated implementation here is in C.

## Test/Build Signals
Signals are the `c++-types` executable and generated outputs like `c++-types.h`, `c++-types.output`, `c++-types.xml`, and `c++-types.gv`. `run` indicates the example is expected to be directly executable.
