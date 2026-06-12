# Research: sources/gcc/gcc/config/riscv/riscv-opts.h

## Purpose
This header centralizes RISC-V target option enums, shared option-related macros, and a few small policy constants. It is the type and macro vocabulary used across the RISC-V backend to interpret ABI, code model, tuning, vector, TLS, and extension-related options.

## Important APIs/Data Structures
- Enums for major target concepts:
  - `riscv_abi_type`
  - `riscv_code_model`
  - `riscv_isa_spec_class`
  - `riscv_microarchitecture_type`
  - `riscv_align_data`
  - `riscv_zilsd_align_type`
  - `stack_protector_guard`
  - `rvv_max_lmul_enum`
  - `arcv_mpy_option_enum`
  - `riscv_multilib_select_kind`
  - `riscv_entity`
  - `stringop_strategy_enum`
  - `vsetvl_strategy_enum`
  - `rvv_vector_bits_enum`
  - `riscv_tls_type`
- Key macros:
  - `TARGET_ZICOND_LIKE`
  - `TARGET_MIN_VLEN`
  - `TARGET_MIN_VLEN_OPTS`
  - `TARGET_MAX_LMUL`
  - `TARGET_VECTOR_AUTOVEC_SEGMENT`
- Extension metadata constants:
  - `EXT_FLAG_MACRO`
  - `BITMASK_NOT_YET_ALLOCATED`

## Control Flow
There is no runtime control flow in the header, but the macros encode target policy. For example, `TARGET_MIN_VLEN` derives a minimum VLEN from the contiguous `riscv_zvl_subext` bit pattern, and `TARGET_ZICOND_LIKE` treats `xventanacondops` as a `zicond` substitute on RV64.

## Dependencies
The header exports globals such as `riscv_abi`, `riscv_cmodel`, `riscv_isa_spec`, and `riscv_microarchitecture` for use elsewhere. It also aligns with extension registry files that use `EXT_FLAG_MACRO` and `BITMASK_NOT_YET_ALLOCATED`.

## Integration Points
- Shared by frontend hooks, pass code, builtin generation, and vector logic.
- Couples vendor extension semantics to option policy through `TARGET_ZICOND_LIKE`.
- Supplies the option enums used by selftests and D frontend hooks.

## Risks
Because many parts of the target share these enums, adding or reordering values can have wide fallout. The `TARGET_MIN_VLEN` macro assumes a contiguous encoding of `zvl` bits; if the bit layout changes, VLEN derivation becomes wrong everywhere. This header also encodes cross-file policy shortcuts, so vendor extension behavior can be altered by seemingly small macro edits.

## Test/Build Signals
There are no direct tests. Failures usually show up as compile-time enum drift, broken option parsing, or downstream logic using the wrong ABI/vector policy. `riscv-selftests.cc` indirectly exercises some of the vector-related option behavior.
