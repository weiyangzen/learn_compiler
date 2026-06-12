# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/mem-extend.c

## Purpose
This compile-only RTL test verifies elimination of a redundant halfword zero-extension in a small arithmetic kernel. The test ties the behavior to `ext_dce` and also forbids the final `zext.h` instruction.

## Important APIs/Data Structures
The file exposes a very small code surface. functions: `foo`.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -O2 -fdump-rtl-ext_dce target guards: dg-skip-if: "" { *-*-* } { "-O0" } } */ backend pass dependency: `ext_dce` RTL dump generation.

## Integration Points
The file integrates with a named RTL optimization pass and uses the dump as the authoritative signal that the intended transformation happened. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-not {\mzext\.h\M} } }; { dg-final { scan-rtl-dump {Successfully transformed} "ext_dce" } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } { "-O0" } } */. Key build options: dg-options: -O2 -fdump-rtl-ext_dce. Positive checks: scan-assembler-not {\mzext\.h\M; scan-rtl-dump {Successfully transformed.
