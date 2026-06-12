# Research: sources/gcc/gcc/config/riscv/riscv-scalar-crypto.def

## Purpose
This file declares RISC-V scalar crypto and related bitmanip builtins. It is a macro-driven builtin catalog rather than executable code.

## Important APIs/Data Structures
- Uses three declarative forms:
  - `RISCV_BUILTIN(...)`
  - `DIRECT_BUILTIN(...)`
  - `RISCV_BUILTIN_NO_PREFIX(...)`
- Covered extension families include:
  - `ZBKB`
  - `ZBKX`
  - `ZKND`
  - `ZKNE`
  - `ZKNH`
  - `ZKSH`
  - `ZKSED`
  - `ZBB`
- Entries encode:
  - builtin name or opcode stem
  - function type code from `riscv-ftypes.def`
  - enablement predicate tags such as `crypto_zknd64` or `zbb_or_zbkb`

## Control Flow
The file has no runtime control flow. Macro expansion by the includer produces builtin metadata, declarations, or dispatch logic. The mixed use of `DIRECT_BUILTIN` and `RISCV_BUILTIN` suggests two generation paths: some builtins map directly to backend instruction names, while others apply a user-facing name wrapper.

## Dependencies
It depends on the builtin-generation includer and on function-type identifiers defined in `riscv-ftypes.def`. The condition tags also rely on downstream enablement logic keyed to extension availability and XLEN.

## Integration Points
- Supplies the frontend builtin inventory for scalar crypto intrinsics.
- Reuses bitmanip builtin names where extension sharing exists, such as `zbb` versus `zbkb`.
- Complements the non-crypto builtin catalogs such as `riscv-cmo.def`.

## Risks
This file mixes overlapping extension families and XLEN-specific variants, so enablement conditions must be precise. A wrong condition can either expose intrinsics on unsupported targets or hide legal instructions. Because the file is declarative, such bugs often survive until frontend compilation or execution-oriented tests use the affected builtin.

## Test/Build Signals
There are no local selftests. Signals include missing or mistyped builtin names, wrong argument checking, or extension-gating regressions in scalar crypto target tests.
