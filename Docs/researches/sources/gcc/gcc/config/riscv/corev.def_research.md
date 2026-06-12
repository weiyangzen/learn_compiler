# Research: sources/gcc/gcc/config/riscv/corev.def

## Purpose
Defines the CORE-V scalar builtin inventory as a large macro table included by the generic RISC-V builtin registry.

## Important APIs/data structures
- `RISCV_BUILTIN(...)` rows grouped under `XCVMAC`, `XCVALU`, `XCVELW`, and `XCVSIMD`.
- Prototype tags such as `RISCV_SI_FTYPE_SI_SI_SI` and `RISCV_USI_FTYPE_USI_USI_UQI`.
- Availability selectors `cvmac`, `cvalu`, `cvelw`, and `cvsimd`.

## Control flow
This file has no standalone control flow. Inclusion into `riscv-builtins.cc` expands each row into a builtin descriptor used for declaration and later direct insn expansion.

## Dependencies
Requires the surrounding file to define `RISCV_BUILTIN`, the prototype enum space, and availability predicates. It also assumes matching instruction pattern names exist in the backend machine description.

## Integration points
Adds vendor extension builtins to the same scalar builtin table that also consumes `andes.def`, `riscv-cmo.def`, and crypto builtin definition files.

## Risks
Because the file is data-only and large, the main failure mode is stale metadata: wrong prototypes, naming drift, or dead pattern references. Volume increases the chance of table-level copy/paste errors.

## Test/build signals
Successful build confirms only that the macros and pattern names still exist. Real confidence requires targeted builtin compile tests across representative entries from each CORE-V subgroup.
