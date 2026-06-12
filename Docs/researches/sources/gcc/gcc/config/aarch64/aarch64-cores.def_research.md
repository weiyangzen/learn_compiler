# Research: sources/gcc/gcc/config/aarch64/aarch64-cores.def

## Purpose
This file is the declarative catalog of AArch64 CPU cores known to GCC. It is not executable code by itself; instead, it is included under caller-defined `AARCH64_CORE(...)` macros to generate target tables for CPU names, schedulers, default architectures, extension flags, cost models, and implementer/part matching.

## Important APIs/Data Structures
- The file-level contract requires an `AARCH64_CORE(CORE_NAME, CORE_IDENT, SCHEDULER_IDENT, ARCH_IDENT, FLAGS, COSTS, IMP, PART, VARIANT)` macro before inclusion.
- Each row encodes:
  `CORE_NAME`: user-facing `-mcpu` spelling.
  `CORE_IDENT`: internal identifier.
  `SCHEDULER_IDENT`: scheduler model to use for instruction scheduling.
  `ARCH_IDENT`: baseline architecture from `aarch64-arches.def`.
  `FLAGS`: extra ISA extensions beyond the baseline architecture.
  `COSTS`: cost model function/family.
  `IMP`, `PART`, `VARIANT`: implementer/CPU identification values, including Linux `/proc/cpuinfo` matching and `AARCH64_BIG_LITTLE(...)` composites.
- The file contains real cores, aliases, generic cores, and big.LITTLE composite entries spanning Armv8-A, Armv8.x-A, Armv9.x-A, Armv8-R, Apple, NVIDIA, Ampere, Qualcomm, Fujitsu, and others.

## Control Flow
Control flow is externalized to the includer. A consumer defines `AARCH64_CORE` to emit structs, enums, lookup tables, or switch cases, then includes this file once to instantiate those artifacts. The ordering inside the file matters because some aliases or implementer/variant matches depend on earlier entries, such as the explicit note that `"emag"` must remain before `"xgene1"` to preserve variant handling.

## Dependencies
- Baseline architecture identifiers must match definitions in `aarch64-arches.def`.
- Extension flag identifiers must match `aarch64-option-extensions.def`.
- Cost-model and scheduler identifiers must correspond to backend scheduler descriptions and cost routines defined elsewhere.
- Macros such as `AARCH64_BIG_LITTLE`, `INVALID_IMP`, and `INVALID_CORE` are expected from the including context.

## Integration Points
- Command-line CPU selection (`-mcpu=`) depends on the string names and aliases declared here.
- Auto-detection and tuning logic can use implementer/part/variant tuples from this file to map runtime-identifiable cores to GCC internal models.
- Scheduling, cost modeling, and implied extension availability all hinge on the per-entry `SCHEDULER_IDENT`, `COSTS`, `ARCH_IDENT`, and extra `FLAGS`.
- Big.LITTLE composite entries provide a way for tuning/selection code to represent heterogeneous systems as single named targets.

## Risks
- This table is policy-heavy. An incorrect architecture baseline or missing extension flag changes both legality and optimization behavior for the named CPU.
- Alias ordering matters for some cores, and the file documents at least one ordering dependency explicitly. Reordering entries without understanding lookup behavior can change which model matches a given implementer/part/variant tuple.
- Placeholder cost/scheduler choices for some vendors, especially the Apple comments, signal that support is approximate in places; tuning quality can lag behind mere architectural legality.
- Because the file is multi-consumer, any schema change to `AARCH64_CORE` or related macros requires coordinated updates across all includers.

## Test/Build Signals
- Parsing and lookup tests for `-mcpu=` names and aliases are the basic signal.
- Backend tests that inspect enabled feature macros/instructions for specific CPUs validate that `ARCH_IDENT` and extra `FLAGS` are wired correctly.
- Scheduling and tuning regressions often trace back to changed `SCHEDULER_IDENT` or `COSTS` mappings here, even if the compiler still builds cleanly.
- Runtime core-detection or `/proc/cpuinfo` matching tests, where present, are especially valuable for entries using implementer/part/variant fields and `AARCH64_BIG_LITTLE(...)`.
