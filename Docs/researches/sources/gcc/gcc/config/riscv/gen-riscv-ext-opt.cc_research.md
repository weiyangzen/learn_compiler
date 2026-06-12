# Research: sources/gcc/gcc/config/riscv/gen-riscv-ext-opt.cc

## Purpose
Generates the option-definition fragment that declares target variables and masks for individual RISC-V extensions.

## Important APIs/data structures
- `main()`.
- `std::set<std::string> all_vars` to deduplicate flag-group variable declarations.
- Two `DEFINE_RISCV_EXT` macro passes over `riscv-ext.def`.

## Control flow
`main` prints a fixed header, collects all unique `FLAG_GROUP` names from `riscv-ext.def`, emits `TargetVariable` declarations for each `riscv_<group>_subext`, and then performs a second pass emitting `Mask(...) Var(...)` lines for every extension.

## Dependencies
Depends on `riscv-opts.h` and the shape of `DEFINE_RISCV_EXT` rows in `riscv-ext.def`.

## Integration points
This is a build-time code generator, not target runtime logic. Its output is consumed by GCC option-generation machinery for the RISC-V port.

## Risks
The generator is simple, but it assumes stable macro parameter ordering and naming conventions in `riscv-ext.def`. If extension metadata changes format, generated option masks can silently skew.

## Test/build signals
The file has no self-test path. Build-time breakage would appear in generated option fragments, option-table compilation failures, or missing/incorrect extension masks.
