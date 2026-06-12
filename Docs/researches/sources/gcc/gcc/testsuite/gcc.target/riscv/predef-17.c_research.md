# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/predef-17.c

## Purpose
Confirms that the RISC-V front end predefines the expected target macros, and rejects unexpected ones, for the chosen architecture, ABI, tune, or alignment configuration.

## Important APIs/Data Structures
Key symbols: main.

## Control Flow
preprocessor conditionals turn target-macro mismatches into compilation failures; primary entry points in this file are main.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-march=rv64i_zbkb_zbkc_zbkx_zknd_zkne_zknh_zksed_zksh_zkr_zkt -mabi=lp64 -mcmodel=medlow -misa-spec=2.2".

## Integration Points
- plugs into the standard GCC target testsuite flow: compile this one file with the listed options and evaluate the embedded directives.

## Risks
- macro checks are tightly coupled to frontend predefined-macro policy and can fail when feature macro naming evolves.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv64i_zbkb_zbkc_zbkx_zknd_zkne_zknh_zksed_zksh_zkr_zkt -mabi=lp64 -mcmodel=medlow -misa-spec=2.2"
- validation is compile success under the listed target options
