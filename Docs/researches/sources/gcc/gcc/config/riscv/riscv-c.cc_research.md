# Research: sources/gcc/gcc/config/riscv/riscv-c.cc

## Purpose
This file implements the C-family frontend hooks for the RISC-V target. Its main job is to expose the currently selected RISC-V ISA, ABI, code model, vector settings, and security-related options as preprocessor builtins and to register RISC-V-specific pragmas and builtin resolution hooks.

## Important APIs/Data Structures
- `riscv_ext_version_value(unsigned, unsigned)`: encodes extension versions into the integer form used by predefined macros.
- `riscv_cpu_cpp_builtins(cpp_reader *)`: emits `__riscv*` macros based on target flags, ABI, code model, vector configuration, and the active subset list.
- `riscv_pragma_intrinsic(cpp_reader *)`: accepts `#pragma riscv intrinsic("vector" | "xtheadvector" | "xsfvcp")`.
- `riscv_pragma_target_parse(tree, tree)`: applies or restores target options for pragmas, rebuilds builtin macros, and resets cached function target state.
- `riscv_check_builtin_call` and `riscv_resolve_overloaded_builtin`: dispatch validation and overload resolution by builtin class, especially into `riscv_vector::*`.

## Control Flow
`riscv_cpu_cpp_builtins` first emits baseline architecture macros, then layers in ABI and code-model macros, then vector-related macros such as `__riscv_v_intrinsic`, `__riscv_v_min_vlen`, and optional fixed-VLEN reporting. It also emits security macros for shadow stack and landing pad support. Finally it walks `riscv_cmdline_subset_list()` and defines one versioned `__riscv_<ext>` macro per parsed extension, with special handling for `zicsr` and `zifencei`.

Pragma parsing either applies new target attributes or restores a prior target option node, rebuilds the current option node, resets previous function state, and then replays the builtin macro definition pass with unused-macro warnings suppressed.

## Dependencies
The file depends on C frontend headers such as `cpplib.h` and `c-family/c-pragma.h`, target state from `target.h` and `tm_p.h`, and the parsed extension list from `riscv-subset.h`. It also relies on target globals such as `riscv_abi`, `riscv_cmodel`, `rvv_vector_bits`, `flag_cf_protection`, and the various `TARGET_*` predicates.

## Integration Points
- Registers `targetm.resolve_overloaded_builtin`.
- Registers `targetm.check_builtin_call`.
- Registers `targetm.target_option.pragma_parse`.
- Registers the `riscv intrinsic` pragma for C-family languages.
- Bridges generic builtins to `riscv_vector` overload and validation helpers.

## Risks
The file centralizes user-visible preprocessor state, so mismatches between target flags and emitted macros would silently change source-level feature detection. The subset loop also assumes the command-line subset list is authoritative; if parsing and backend enablement diverge, builtin macros can advertise capabilities the backend does not implement. The pragma path mutates global options, so incorrect restore behavior could leak per-function target state.

## Test/Build Signals
There are no local selftests here. Regressions would show up through preprocessor output, pragma handling, builtin overload resolution, and vector intrinsic diagnostics during GCC target testing. Build-time failures would likely appear as signature mismatches against target hook assignments or missing `riscv_vector` entry points.
