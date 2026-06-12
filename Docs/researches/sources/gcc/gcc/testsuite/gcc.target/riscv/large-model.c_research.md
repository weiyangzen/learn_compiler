# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/large-model.c

## Purpose
This compile-only test verifies how the large code model materializes addresses of globals when section anchors are disabled. It expects literal-pool based loads (`LC0`, `LC1`) rather than a smaller-model sequence.

## Important APIs/Data Structures
The file exposes a very small code surface. the test relies mainly on one small helper function plus DejaGNU directives.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -march=rv64gc -mabi=lp64 -fno-section-anchors -mcmodel=large -fno-pie target guards: dg-skip-if: "" { *-*-* } {"-O0"} } */.

## Integration Points
The file integrates with large-model symbol materialization and literal-pool generation in the RISC-V backend. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-times "ld.*LC0" 1 } }; { dg-final { scan-assembler-times "ld.*LC1" 1 } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } {"-O0"} } */. Key build options: dg-options: -march=rv64gc -mabi=lp64 -fno-section-anchors -mcmodel=large -fno-pie. Positive checks: scan-assembler-times "ld.*LC0" 1; scan-assembler-times "ld.*LC1" 1.
