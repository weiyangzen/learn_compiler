# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/mcpu-tt-ascalon-d8.c

## Purpose
This compile-only preprocessor test validates that `-mcpu` selects the expected RISC-V ISA/extension macro set. The source encodes the expected architecture contract directly in `#if` checks (`Tenstorrent tt-ascalon-d8 => rv64imafdcv_zic64b_zicbom_zicbop_zicboz_ziccamoa_ziccif_zicclsm_ziccrse_zicond_zicsr_zifencei_zihintntl_zihintpause_zimop_za64rs_zawrs_zfa_zfbfmin_zfh_zcb_zcmop_zba_zbb_zbs_zvbb_zvbc_zvfbfwma_zvfh_zvkng_zvl256b`).

## Important APIs/Data Structures
The file exposes a very small code surface. the test relies mainly on one small helper function plus DejaGNU directives. The important “data structure” here is really the preprocessor feature set: the `#if` block is the executable specification for which `__riscv_*` macros must or must not be defined.

## Control Flow
Preprocessor conditionals run first and act as hard gates: any unexpected macro configuration turns into an immediate compile/preprocess failure via `#error`.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. mode: dg-do: compile options: dg-options: -mcpu=tt-ascalon-d8 -mabi=lp64d target guards: dg-skip-if: "-march given" { *-*-* } { "-march=*" } } */.

## Integration Points
This file integrates with the `-mcpu` to `-march` expansion logic and the preprocessor macro definitions that expansion feeds.

## Risks
The test will fail if the canonical macro set for the named CPU changes, even when the change is intentional and documented elsewhere.

## Test/Build Signals
Execution mode: dg-do: compile. Skip/guard signals: "-march given" { *-*-* } { "-march=*" } } */. Key build options: dg-options: -mcpu=tt-ascalon-d8 -mabi=lp64d.
