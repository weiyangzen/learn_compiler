# Research: sources/gcc/gcc/config/mips/mips-ftypes.def

## Purpose
This definition file enumerates the function-type signatures used by MIPS built-in functions.

## Important APIs/Data Structures
- The file repeatedly invokes `DEF_MIPS_FTYPE(NARGS, (RET, ARG1, ...))`.
- Type codes include scalar pseudo-types like `VOID`, `INT`, `POINTER`, machine modes like `SI`, `DI`, `SF`, `DF`, and many vector modes such as `V16QI`, `V4SF`, `UV8HI`, and `V2DF`.
- Comments specify that the list should remain lexicographically sorted by the signature tuple.

## Control Flow
There is no runtime control flow. Consumers include the file with a definition of `DEF_MIPS_FTYPE` to generate enums, tables, or declarations describing builtin prototypes.

## Dependencies
- Depends on surrounding mode/type code definitions in the MIPS backend.
- Used by builtin-definition infrastructure elsewhere in the target.

## Integration Points
- Central data source for MIPS builtin prototype construction, especially for DSP, MSA, Loongson, and other vector/scalar builtin families.

## Risks
- The file is long and mechanically structured, so a single signature error can mis-type a builtin without obvious local context.
- Sorted-order expectations matter for maintainability and potentially for generated-table stability.

## Test/Build Signals
Signals include successful builtin-table generation and compile-time tests that verify the types of representative MIPS builtins.
