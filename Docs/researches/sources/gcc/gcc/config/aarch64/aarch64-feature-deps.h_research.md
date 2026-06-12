# Research: sources/gcc/gcc/config/aarch64/aarch64-feature-deps.h

## Purpose
This header builds compile-time feature-dependency metadata for AArch64 architectural extensions, architectures, CPUs, and FMV feature sets. It turns declarative `.def` files into constexpr bitmasks describing transitive enables, disables, aliases, and CPU capability closures.

## Important APIs/Data Structures
The core abstraction is `feature_deps::info<aarch64_feature>`, specialized per feature through macros. Key helpers are the variadic constexpr functions `get_flags`, `get_enable`, and `get_flags_off`. Important generated constants include `info<...>::flag`, `info<...>::enable`, `info<...>::explicit_on`, `root_off_<IDENT>`, `cpu_<CORE_IDENT>`, `fmv_deps_<FEAT_NAME>`, and `alias_prefer_over_flags_<IDENT>`.

## Control Flow
There is no runtime control flow; the file performs constexpr composition during compilation. It first computes `alias_flags` from `aarch64-option-extensions.def`, then emits one `info<>` specialization per feature and architecture, relying on topological ordering in the `.def` files so that dependency references are already defined. `get_flags_off(mask)` computes reverse implications for disabling features, while later macro expansions derive CPU-wide and FMV-wide closures.

## Dependencies
This header depends on types like `aarch64_feature`, `aarch64_feature_flags`, and macro definition files `aarch64-option-extensions.def`, `aarch64-arches.def`, and `aarch64-cores.def`. It assumes those files are topologically ordered with respect to feature dependencies.

## Integration Points
The generated constexpr sets are usable anywhere the AArch64 backend needs fast, compile-time feature-relationship logic: option parsing, FMV validation, CPU feature expansion, alias handling, and negative-option propagation.

## Risks
The main risk is silent semantic breakage if the `.def` files lose topological ordering or if alias semantics change without updating the masking logic. Because everything is constexpr and macro-generated, diagnostics can be difficult to interpret when a dependency graph becomes inconsistent.

## Test/Build Signals
Build success validates type/macro compatibility and catches some ordering errors. Stronger signals come from target-option tests that exercise `+feature`, `+nofeature`, CPU aliases, and FMV feature expansion, since those are the runtime consumers of these constexpr dependency sets.
