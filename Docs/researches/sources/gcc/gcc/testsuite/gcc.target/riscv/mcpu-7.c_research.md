# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/mcpu-7.c

## Purpose
This compile-only test verifies option-priority behavior around `-mcpu` and `-mtune`, rather than ISA macro exposure. It checks that the scheduler dump reflects the tuning model named in the command line and not the fallback implied by `-mcpu`.

## Important APIs/Data Structures
The file exposes a very small code surface. the test relies mainly on one small helper function plus DejaGNU directives.

## Control Flow
The source is intentionally minimal; control flow mainly exists so the compiler will enter the backend path named by the directive scans.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -mcpu=sifive-s21 -mtune=sifive-u74 -fdump-rtl-sched2-details -march=rv32i -mabi=ilp32 target guards: dg-skip-if: "" { *-*-* } { "-O0" "-O1" "-Og" } } */ backend pass dependency: `sched2` pipeline dump generation.

## Integration Points
This file integrates with the scheduler description chosen by `-mtune`; the scan targets the internal pipeline class name in the RTL dump. The final DejaGNU checks are the observable contract: { dg-final { scan-rtl-dump "simple_return\[ \]+:sifive_7_B" "sched2" } }

## Risks
The test will fail if the canonical macro set for the named CPU changes, even when the change is intentional and documented elsewhere. The dump scan reaches into internal scheduler naming, so backend refactors that preserve behavior can still require test updates.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "" { *-*-* } { "-O0" "-O1" "-Og" } } */. Key build options: dg-options: -mcpu=sifive-s21 -mtune=sifive-u74 -fdump-rtl-sched2-details -march=rv32i -mabi=ilp32. Positive checks: scan-rtl-dump "simple_return\[ \]+:sifive_7_B" "sched2".
