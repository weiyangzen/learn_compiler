# Research: sources/bison/examples/c/mfcalc/Makefile

## Purpose
This standalone Makefile builds the multi-function calculator (`mfcalc`) example directly from its grammar. It documents the direct Bison-plus-compiler workflow for a slightly richer single-file calculator.

## Important APIs/Data Structures
Its main interfaces are `BASE`, `BISON`, the `%.y -> %.c/.html/.gv` generation rule, the generic `%: %.c` compilation rule, and the `clean` target. Unlike some other examples, it does not request a generated header because the grammar can remain self-contained.

## Control Flow
A normal build generates `mfcalc.c` and report files from the grammar, compiles the generated source into the `mfcalc` executable, and offers `run` for interactive execution. `clean` removes the executable, generated parser source, reports, and output file.

## Dependencies
It depends on GNU Make, Bison, a C compiler, and the grammar file's embedded support code. No separate scanner or support objects are expected by this standalone recipe.

## Integration Points
This Makefile corresponds to the Automake integration in `mfcalc/local.mk` and to `mfcalc.test`, which exercises the built program. It is also a direct sibling to the simpler `rpcalc` and `calc` standalone recipes.

## Risks
The risk profile is low but intentionally narrow: if the example ever grows auxiliary sources or header dependencies, the `%: %.c` shortcut stops being sufficient. Portability is still limited to GNU Make and common Unix compiler flag conventions.

## Test/Build Signals
Signals include the `mfcalc` executable and generated `mfcalc.html`, `mfcalc.gv`, `mfcalc.xml`, and `mfcalc.output` artifacts. The separate `run` target indicates intended interactive use.
