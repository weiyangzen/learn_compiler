# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/jump-table-large-code-model.c

## Purpose
This compile-only test checks switch lowering when `-mcmodel=large` is active. The regression target is jump-table placement: the test rejects a `.rodata` jump-table layout that would be unsuitable for this configuration.

## Important APIs/Data Structures
The file exposes a very small code surface. the test relies mainly on one small helper function plus DejaGNU directives.

## Control Flow
At the C level the only real control flow is a `switch`, which exists to make GCC consider jump-table lowering under the selected code model.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -march=rv64gc -mabi=lp64 -mcmodel=large -fno-pie.

## Integration Points
The file integrates with switch lowering, jump-table placement, and section assignment under the large code model. The final DejaGNU checks are the observable contract: { dg-final { scan-assembler-not "\.section	\.rodata" } }

## Risks
The file uses exact textual scans over assembler, dumps, or macro names, so it is more brittle to backend wording changes than to semantic regressions in generated code. Several checks are negative scans (`scan-...-not`), which means unrelated instruction scheduling or cleanup changes can surface as test failures if they accidentally introduce forbidden text.

## Test/Build Signals
Execution mode: dg-do: compile. Key build options: dg-options: -march=rv64gc -mabi=lp64 -mcmodel=large -fno-pie. Positive checks: scan-assembler-not "\.section	\.rodata". Negative checks: \.section	\.rodata.
