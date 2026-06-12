# Research: sources/gcc/gcc/config/riscv/riscv-protos.h

## Purpose
This header is the central declaration surface for the RISC-V backend. It gathers target enums, structs, pass factories, builtin interfaces, vector helper APIs, selftest entry points, fusion declarations, and vendor helper declarations into one shared interface.

## Important APIs/Data Structures
- Core backend data types:
  - `enum riscv_symbol_type`
  - `enum riscv_address_type`
  - `struct riscv_address_info`
  - `struct riscv_cpu_info`
  - `struct common_vector_cost`
  - `struct scalable_vector_cost`
  - `struct regmove_vector_cost`
  - `struct cpu_vector_cost`
  - `struct riscv_tune_info`
- Broad API families:
  - assembly and symbol helpers
  - address legitimacy and move expansion helpers
  - prologue/epilogue and calling-convention helpers
  - builtin initialization and expansion
  - pass factory functions such as `make_pass_shorten_memrefs` and `make_pass_combine_popretz`
  - selftest entry `selftest::riscv_run_selftests`
  - large `namespace riscv_vector` API for vector builtins, mode selection, and RTL expansion
  - fusion declarations including `enum riscv_fusion_pairs`

## Control Flow
The header itself has no runtime control flow, but it partitions the backend into clear interfaces. Consumers include target hooks, RTL passes, vector expanders, and frontend builtin machinery. The header also acts as a coupling point: adding a new pass or vector helper normally requires updating this declaration surface.

## Dependencies
This file depends on many GCC core types such as `rtx`, `tree`, `machine_mode`, and `rtl_opt_pass`. Within the listed subset, it connects directly to `riscv-c.cc`, `riscv-fusion.cc`, `riscv-selftests.cc`, `riscv-shorten-memrefs.cc`, and `riscv-opt-popretz.cc`.

## Integration Points
- Shared declaration hub for most of the RISC-V port.
- Exports pass constructors used by `riscv-passes.def`.
- Exports the vector and fusion APIs used by frontend hook code and scheduler code.

## Risks
This header is broad enough that declaration drift is a real maintenance risk. A signature change here can ripple through many target files. The large `riscv_vector` namespace also means this header carries substantial compile-time coupling, which can hide ownership boundaries and make refactors expensive.

## Test/Build Signals
Problems usually surface immediately at compile time as missing declarations or mismatched signatures. Indirect runtime signals include broken pass registration, missing vector builtin expansion, or unavailable selftest/fusion interfaces.
