# Research: sources/bison/examples/c/reccalc/Makefile

## Purpose
This standalone Makefile builds `reccalc`, the recursive calculator example that uses both Bison and Flex and generates a scanner header as well as scanner source. It documents the extra build edges required when the parser includes scanner-generated declarations and the scanner includes parser-generated declarations.

## Important APIs/Data Structures
Important interfaces are `BISON`, `FLEX`, the parser-generation rule, the scanner-generation rule `%.l -> %.c %.h`, explicit dependencies `scan.o: parse.h` and `parse.o: scan.h`, the final link target, and `CLEANFILES` for both parser and scanner outputs.

## Control Flow
The build first generates `parse.c/parse.h` and `scan.c/scan.h`, then compiles both objects in an order constrained by the explicit header dependencies, and finally links the `reccalc` executable. `run` executes it interactively; `clean` removes all generated artifacts.

## Dependencies
It depends on GNU Make, Bison, Flex support for scanner-header generation, and a C compiler. The grammar's epilogue includes `scan.h`, so both generators must participate correctly for the build to succeed.

## Integration Points
This file is the direct-build counterpart to `reccalc/local.mk` and packages the same parser/scanner pair tested by `reccalc.test`. It is the standalone illustration of a mutually dependent generated parser/scanner pair.

## Risks
The main risk is dependency ordering: parser and scanner outputs depend on each other indirectly, so stale or missing headers can break incremental and parallel builds. Flex version differences around `--header` support are another portability concern.

## Test/Build Signals
Signals include generation of `parse.[ch]` and `scan.[ch]`, successful linking of `reccalc`, and cleanup entries that explicitly mention both generator families. The `run` target indicates the executable is meant to be exercised directly.
