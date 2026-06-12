# Research: sources/gcc/gcc/config/aarch64/aarch64-option-extensions.def

## Purpose
This definition file is the master catalog of AArch64 ISA extension options and function-multiversioning features. It records feature names, dependency relationships, alias behavior, explicit enable/disable side effects, and Linux `/proc/cpuinfo` feature strings.

## Important APIs/data structures
- Primary generator macros are `AARCH64_OPT_EXTENSION`, `AARCH64_OPT_EXTENSION_ALIAS`, `AARCH64_FMV_FEATURE`, and the convenience wrapper `AARCH64_OPT_FMV_EXTENSION`.
- Each entry encodes a public option name, an internal identifier, dependency lists, explicit-on/off propagation, alias preference rules, and a feature-detection string.
- The file includes a long top-of-file contract describing topological ordering, transitive dependency semantics, and the requirement to mirror macro-shape changes in `config.gcc`.
- The visible inventory spans foundational features (`fp`, `simd`, `sve`, `sve2`, `sme`) through newer extensions such as `fp8`, `lut`, `mops-go`, `sve2p3`, and `sme2p3`.

## Control flow
- There is no direct runtime logic. GCC includes this file repeatedly with different macro definitions to generate enums, tables, dependency checks, FMV metadata, and option parsing support.
- Alias entries such as `crypto`, `sve2-aes`, and `sve2-bitperm` encode more complex on/off behavior than simple one-bit features.
- The order of definitions matters because dependency validation expects topological ordering by `REQUIRES` and `EXPLICIT_ON`.

## Dependencies
- Consumed by target option and multiversioning generation code elsewhere in GCC.
- Semantically tied to `aarch64-feature-deps.h`, `config.gcc`, and any code that interprets the resulting feature identifiers.
- Feature strings are Linux-oriented and depend on kernel/userland naming conventions in `/proc/cpuinfo`.

## Integration points
- Feeds the target-option parser, feature dependency resolver, CPU auto-detection, and function multiversioning selection logic.
- Connects directly to builtin gating and pragma builtin files through identifiers like `AARCH64_FL_FP8`, `AARCH64_FL_LUT`, and `AARCH64_FL_SIMD`.
- The feature catalog is also the backbone for architecture string normalization and alias preference emission.

## Risks
- Dependency or alias mistakes can create unsound feature combinations, especially when explicit-on and explicit-off semantics intentionally diverge from transitive `REQUIRES`.
- The comments explicitly warn that macro-contract changes must be mirrored in `config.gcc`; failure there would cause host/target configuration skew.
- Newer extensions with empty feature strings are intentionally not auto-detected yet, which is safe but can lag hardware support.

## Test/build signals
- The heavy comment contract and topological-order requirement are strong signals that this file is generated/consumed by multiple subsystems and must remain mechanically consistent.
- Option parsing, FMV, and auto-detection tests are the main regression surface.
- The breadth of features listed suggests frequent cross-checking against ACLE and architecture revision tests.
