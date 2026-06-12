# Research: sources/gcc/gcc/config/loongarch/loongarch-ftypes.def

## Purpose
This definition file is the prototype catalog for LoongArch builtins. It lists every distinct builtin signature used by the target so `loongarch-builtins.cc` can generate both a function-type enum and the corresponding GCC `tree` function types from one source of truth.

## Important APIs/data structures
- Repeated `DEF_LARCH_FTYPE(NARGS, (RET, ARG1, ...))` entries.
- Type-code vocabulary including scalar modes (`QI`, `SI`, `DF`, etc.), vector modes (`V16QI`, `V8SF`, etc.), unsigned-vector modes (`UV*`), and abstract codes such as `VOID`, `INT`, and `POINTER`.
- Implicit ordering requirement: the list is documented as lexicographically sorted by the `LIST` argument.

## Control flow
There is no runtime control flow. The file is included with different macro definitions to:
- generate `enum loongarch_function_type` members, and
- expand each enum entry into a `build_function_type_list(...)` case in `loongarch_build_function_type()`.

## Dependencies
- Consumed directly by `loongarch-builtins.cc`.
- Its type-code names must match the `LARCH_ATYPE_*` macros and machine modes available in that implementation file.

## Integration points
- Every builtin descriptor in `loongarch_builtins[]` references one enum generated from this file.
- Adding a new builtin signature requires updating this file before the builtin table can name the new function-type code.
- The breadth of vector signatures mirrors the LSX/LASX builtin surface and therefore couples this file to the target’s machine-mode inventory.

## Risks
- Because the file is a hand-maintained signature registry, duplicates, missing entries, or out-of-sync type-code names will break builtin registration or misdeclare frontend signatures.
- The documented lexicographic ordering is not mechanically enforced here; drift makes manual review harder and increases merge risk.
- Signature reuse is beneficial, but an incorrect reused prototype can silently affect many builtins at once.

## Test/build signals
- Build failures surface quickly if a referenced `LARCH_*_FTYPE_*` enum is missing or if a type code does not have a matching `LARCH_ATYPE_*` definition.
- Frontend tests for builtin type checking are the main semantic signal that these prototypes match actual builtin expectations.
