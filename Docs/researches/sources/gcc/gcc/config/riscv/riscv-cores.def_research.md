# Research: sources/gcc/gcc/config/riscv/riscv-cores.def

## Purpose
This file is the declarative registry of recognized RISC-V tune names and core names. It maps user-facing `-mtune` and `-mcpu`-style strings to pipeline model identifiers, tune-info objects, default architecture strings, and scheduler microarchitecture names.

## Important APIs/Data Structures
- `RISCV_TUNE(TUNE_NAME, PIPELINE_MODEL, TUNE_INFO)`: defines tuning targets such as `generic`, SiFive series, Andes series, T-Head cores, XiangShan cores, SpacemiT X60, and MIPS P8700.
- `RISCV_CORE(CORE_NAME, ARCH, MICRO_ARCH)`: defines named cores with default `-march` strings and associated tune targets.
- The data captures:
  - string names visible to users
  - pipeline model selectors used by the scheduler
  - tune-info identifiers expected to exist in target code
  - large default ISA strings for vendor cores with many mandatory extensions

## Control Flow
There is no runtime control flow in the file itself. The includer chooses how to interpret the declarations, typically building lookup tables or enumerations. Conceptually, tuning lookups resolve a string to a pipeline/tune model, while core lookups resolve a core string to a default architecture plus a microarchitecture key.

## Dependencies
The file depends on the includer defining `RISCV_TUNE` and `RISCV_CORE`. The identifiers in the third argument of `RISCV_TUNE` and the third argument of `RISCV_CORE` must match tuning data and scheduler attributes elsewhere in the target.

## Integration Points
- Connects user target selection strings to backend tune models.
- Supplies default architecture strings for named cores.
- Couples core descriptions with vendor extension inventories from the various extension definition files.

## Risks
The longest core entries embed very large architecture strings. Any typo in those strings changes target enablement and can be hard to detect locally. The file also has an implicit synchronization requirement with pipeline models and tune info definitions; renaming one side without the other breaks target selection. Since the data mixes architecture defaults and scheduling identities, mismatches can produce legal code with the wrong performance model.

## Test/Build Signals
No local tests exist here. Build failures would occur if an includer references undefined pipeline or tune identifiers. Runtime-facing regressions would appear as rejected core names, wrong default `-march` expansion, or unexpected scheduling behavior under target-specific tests.
