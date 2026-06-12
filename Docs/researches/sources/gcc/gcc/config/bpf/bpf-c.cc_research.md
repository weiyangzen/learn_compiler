# Research: sources/gcc/gcc/config/bpf/bpf-c.cc

## Purpose
This file implements BPF-specific frontend preprocessor builtins for C-family languages. It defines architecture, endianness, ISA version, and feature macros that user code can inspect.

## Important APIs/Data Structures
- `void bpf_target_macros (cpp_reader *pfile)` is the only exported routine.
- It emits `__BPF__`, `__bpf__`, `__BPF_BIG_ENDIAN__` or `__BPF_LITTLE_ENDIAN__`, `__BPF_CPU_VERSION__`, and several `__BPF_FEATURE_*` macros.
- The logic depends on global target state such as `TARGET_BIG_ENDIAN`, `bpf_isa`, `bpf_has_alu32`, `bpf_has_jmp32`, `bpf_has_jmpext`, `bpf_has_bswap`, `bpf_has_sdiv`, and `bpf_has_smov`.

## Control Flow
- The function defines generic BPF macros first.
- It branches on endianness to emit the correct byte-order macro.
- It switches on `bpf_isa` to set a numeric CPU version and traps with `gcc_unreachable()` on invalid values.
- It then emits feature macros in two phases:
  - feature bits directly controlled by option state
  - features implied by ISA version 4 or newer

## Dependencies
- Includes GCC frontend headers `c-family/c-common.h` and `cpplib.h`.
- Called through `TARGET_CPU_CPP_BUILTINS` defined in `bpf.h`.
- Shares option state with `bpf-opts.h` enums and `bpf.cc` option initialization.

## Integration Points
- Runs during preprocessing before parsing user code.
- Provides the public macro surface for BPF-targeted source and runtime headers.
- Reflects option normalization done later in `bpf_option_override`, so consistency between the two files matters.

## Risks
- If feature globals are not initialized consistently, emitted macros can diverge from real backend capabilities.
- The function hard-fails on unknown ISA values, so enum drift between option parsing and this file is dangerous.
- Because the macros are user-visible, changes are source-compatibility changes for BPF programs.

## Test/Build Signals
- Preprocessor tests should verify macro sets across ISA versions, endianness modes, and feature toggles.
- Option-normalization tests should ensure the emitted macros match backend codegen behavior for version-derived features.
