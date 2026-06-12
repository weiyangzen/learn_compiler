# Research: sources/gcc/gcc/config/riscv/andes.def

## Purpose
Lists scalar Andes-specific builtins for the generic RISC-V builtin registry, covering performance instructions and scalar BF16 conversion helpers.

## Important APIs/data structures
- `RISCV_BUILTIN(...)` entries for `XANDESPERF`.
- `RISCV_BUILTIN_NO_PREFIX(...)` entries for scalar BF16 conversions.
- Availability tags `andesperf32`, `andesperf64`, and `andesbfhcvt`.

## Control flow
The file has no independent logic. It is textually included into `riscv-builtins.cc`, where each macro entry becomes a `riscv_builtin_description` row with name, insn code, prototype, and availability predicate.

## Dependencies
Depends on `riscv-builtins.cc` to define the builtin macros and on matching instruction patterns such as `CODE_FOR_riscv_nds_ffbsi` or scalar BF16 conversion patterns.

## Integration points
Integrates Andes scalar extensions into the same scalar builtin path used by CORE-V and standard RISC-V builtins, unlike the separate RVV custom intrinsic framework.

## Risks
Errors are mostly registry drift: wrong prototype enums, missing pattern names, or wrong availability predicates lead to broken builtins or mis-declared interfaces.

## Test/build signals
Compile-time failures occur if referenced insn names or prototype enums disappear. Runtime confidence comes from builtin expansion tests that check both declaration and emitted instruction selection.
