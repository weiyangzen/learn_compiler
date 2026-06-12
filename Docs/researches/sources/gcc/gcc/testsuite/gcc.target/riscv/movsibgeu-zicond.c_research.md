# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/movsibgeu-zicond.c

## Purpose
This compile-only RISC-V testsuite case checks how GCC lowers `w >= x ? y : z` in `movsigeu` for `SI / 32-bit integer mode`. The file is a focused CE1/noce regression for the `branched` path, using the Zicond conditional-zero instructions enabled in -march and the exact branch-cost/tune settings from the DejaGNU options.

## Important APIs/Data Structures
The file exposes a very small code surface. typedefs: int_t; functions: `movsigeu`. The key tested API surface is the ternary return expression `w >= x ? y : z` operating on `SI / 32-bit integer mode`. The adjacent comment documents the expected `branched` shape that later assembler scans enforce.

## Control Flow
The source body is a single ternary expression, so all interesting behavior comes from CE1/noce deciding whether that select becomes a branch, a conditional-move idiom, or the documented `branched` sequence. The test then inspects the CE1 dump to prove whether if-conversion succeeded or was intentionally avoided for this variant.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile { target { ! riscv_abi_e options: dg-options: -march=rv64gc_zicond -mtune=rocket -mbranch-cost=3 -fdump-rtl-ce1; dg-options: -march=rv32gc_zicond -mtune=rocket -mbranch-cost=3 -fdump-rtl-ce1 target guards: dg-skip-if: "" { *-*-* } { "-O0" "-Og" "-Os" "-Oz" } } */ backend pass dependency: CE1/noce RTL dump generation.

## Integration Points
It integrates directly with RISC-V if-conversion and backend movcc pattern selection, using assembler scans plus CE1 dump checks to pin down which lowering path wins. The integration point is specifically the Zicond-backed `czero.eqz`/`czero.nez` alternative, or the deliberate absence of that alternative when the file expects a branch. The final DejaGNU checks are the observable contract: { dg-final { scan-rtl-dump-not "Conversion succeeded on pass \[0-9\]+\\." "ce1" } }; { dg-final { scan-rtl-dump-not "if-conversion succeeded through" "ce1" } }; { dg-final { scan-assembler-times "\\s(?:bgeu|bgtu|bleu|bltu)\\s" 1 } }; { dg-final { scan-assembler-not "\\s(?:sgtu|sltu)\\s" } }; ...

## Risks
This file is sensitive to heuristic changes in `-mbranch-cost`, tuning models, and CE1/noce profitability; a legitimate backend improvement can flip the expected strategy and break the scan. Instruction-name scans are brittle across mnemonic renames or alternative but equivalent compare/select sequences. Several checks are negative scans (`scan-...-not`), which means unrelated instruction scheduling or cleanup changes can surface as test failures if they accidentally introduce forbidden text.

## Test/Build Signals
Execution mode: dg-do: compile { target { ! riscv_abi_e. Skip/guard signals: "" { *-*-* } { "-O0" "-Og" "-Os" "-Oz" } } */. Key build options: dg-options: -march=rv64gc_zicond -mtune=rocket -mbranch-cost=3 -fdump-rtl-ce1; dg-options: -march=rv32gc_zicond -mtune=rocket -mbranch-cost=3 -fdump-rtl-ce1. Positive checks: scan-rtl-dump-not "Conversion succeeded on pass \[0-9\]+\\." "ce1"; scan-rtl-dump-not "if-conversion succeeded through" "ce1"; scan-assembler-times "\\s(?:bgeu|bgtu|bleu|bltu)\\s" 1; scan-assembler-not "\\s(?:sgtu|sltu)\\s"; scan-assembler-not "\\sczero\\.eqz\\s"; scan-assembler-not "\\sczero\\.nez\\s"; .... Negative checks: Conversion succeeded on pass \[0-9\]+\\.; if-conversion succeeded through; \\s(?:sgtu|sltu)\\s; \\sczero\\.eqz\\s; \\sczero\\.nez\\s; \\s(?:seqz|snez)\\s.
