# Research: sources/gcc/gcc/config/riscv/riscv-ftypes.def

## Purpose
This file enumerates the builtin function prototype shapes used by the RISC-V target. It is a compact, macro-driven type catalog consumed when generating builtin declarations and type tables.

## Important APIs/Data Structures
- Each line is `DEF_RISCV_FTYPE (NARGS, (RET, ARG1, ...))`.
- The catalog covers:
  - nullary result types such as `USI` and `VOID`
  - pointer-taking void operations like `(VOID, VOID_PTR)`
  - unary integer, BF16, and FP conversion shapes
  - binary and ternary integer forms used by bitmanip, crypto, and cache-management builtins
  - a small set of quaternary forms

## Control Flow
There is no runtime control flow. The includer defines `DEF_RISCV_FTYPE` and converts each prototype tuple into enums, type nodes, or dispatch metadata. The ordering in the file therefore matters as part of the generated builtin type namespace.

## Dependencies
The file depends on the macro consumer to define `DEF_RISCV_FTYPE` and on builtin declaration files such as `riscv-cmo.def` and `riscv-scalar-crypto.def` using the generated type names consistently.

## Integration Points
- Supplies the type-code vocabulary referenced by builtin definition files.
- Bridges abstract builtin metadata to concrete frontend function type construction.

## Risks
This file is easy to underestimate because it is small and declarative. If a builtin references a nonexistent or wrong prototype shape, the generated frontend interface can accept incorrect argument counts or types. Reordering or removing entries can also destabilize generated identifiers depending on how the includer materializes the catalog.

## Test/Build Signals
There are no standalone tests. Problems typically show up as build failures in builtin generation or as frontend type-checking regressions for target intrinsics.
