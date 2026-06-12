# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/stdcompat__native.mli

## Purpose
This interface is a tiny capability probe for the `stdcompat-current` package. By exporting only `val native : bool`, it gives callers a stable way to branch on whether the package was built for a native-code capable environment.

## Important APIs/data structures
The entire public surface is the boolean value `native`. There are no custom data structures, functors, or exceptions; the module is intentionally minimal so other code can consult one build-time fact without pulling in heavier dependencies.

## Control flow
The interface itself is declarative. Runtime control flow is pushed to consumers, which typically read `native` and choose an implementation path, optimization, or tool invocation based on that flag.

## Dependencies
No explicit module dependencies appear in the interface. The main dependency is the package build system, which must arrange for the implementation to reflect the actual compiler/runtime capabilities consistently.

## Integration points
This module is a narrow integration seam between the package build configuration and higher-level compatibility code. Any code that needs to know whether native compilation support is available can depend on this module without importing toolchain-specific logic directly.

## Risks
A single stale boolean is enough to misroute build or runtime behavior, so the core risk is configuration drift between the implementation of `native` and the actual compiler environment. Because the interface is so small, tests may forget to cover it explicitly.

## Test/build signals
The main signal is consistency across build modes: the implementation should produce a boolean that matches the active toolchain, and any consumers gated on `native` should compile and behave correctly in both bytecode-only and native-capable environments.
