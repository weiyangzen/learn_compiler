# Research: sources/cmake/Source/cmGeneratorTarget_Link.cxx

## Purpose

This file implements generate-time link graph resolution for `cmGeneratorTarget`. It computes link implementations, link interfaces, propagated link languages, runtime language libraries, and validation of final link items. It is the main place where raw `LINK_LIBRARIES` and `INTERFACE_LINK_LIBRARIES*` properties become structured `cmLinkItem` graphs.

## Important APIs And Data Structures

- `GetLinkClosure` and `ComputeLinkClosure`: derive the preferred linker language plus the transitive set of link languages.
- `GetLinkImplementation`, `GetLinkImplementationLibraries`, `ComputeLinkImplementationLibraries`: resolve direct and injected implementation libraries.
- `GetLinkInterface`, `GetLinkInterfaceLibraries`, `ComputeLinkInterfaceLibraries`, `ComputeLinkInterface`: build exported usage requirements and runtime shared-library deps.
- `CheckLinkLibraries`, `VerifyLinkItemColons`, `VerifyLinkItemIsTarget`: post-generation validation helpers.
- `ResolveTargetReference`, `ResolveLinkItem`, `LookupLinkItem`, `ExpandLinkItems`: parse and resolve link entries with backtraces and link features.
- Key structures include `LinkClosure`, `LinkImplClosure`, `ImportInfo`, `TransitiveLinkImpl`, and the head-target-indexed link-interface caches.

## Control Flow

Link computation is lazy and heavily cached. `GetLinkImplementation*` computes the implementation side from `LINK_LIBRARIES`, evaluating generator expressions with DAG checking, resolving aliases and target references, separating explicit external object files, tracking context sensitivity, and recording implicitly observed null properties. `TransitiveLinkImpl` then injects `INTERFACE_LINK_LIBRARIES_DIRECT` items before original direct dependencies and removes entries excluded by `INTERFACE_LINK_LIBRARIES_DIRECT_EXCLUDE`.

Interface computation follows a parallel path. `ComputeLinkInterfaceLibraries` expands `INTERFACE_LINK_LIBRARIES`, `..._DIRECT`, and `..._DIRECT_EXCLUDE`. `ComputeLinkInterface` then adds runtime shared-library deps and language propagation for static libraries, plus multiplicity handling. Imported targets route through `GetImportLinkInterface`, which reuses cached `ImportInfo`.

Link-language closure is computed from the implementation languages plus languages reachable through link interfaces. If language-sensitive generator expressions force a second pass, the code recomputes and rejects cases where the second pass changes the chosen linker language.

## Dependencies

The file depends on `cmComputeLinkInformation`, `cmGeneratorExpression`, `cmGeneratorExpressionDAGChecker`, `cmLinkItem`, `cmLocalGenerator`, `cmGlobalGenerator`, `cmTarget`, `cmPolicies`, `cmDiagnostics`, `cmSourceFile`, `cmSourceFileLocationKind`, `cmSystemTools`, and `cmake`.

## Integration Points

- `cmComputeLinkInformation` consumes the resolved implementation/interface structures from this file.
- Compatibility checking is triggered after link info creation via `CheckPropertyCompatibility`.
- Device-link, runtime-library, and synthetic-target behavior from other `cmGeneratorTarget_*` units depend on the link graphs computed here.

## Risks

- The file mixes direct properties, transitive usage requirements, imported-target metadata, and generator-expression evaluation; subtle ordering bugs would alter final link lines.
- Self-links, unresolved `::` names, and non-target link items under `LINK_LIBRARIES_ONLY_TARGETS` all produce fatal diagnostics.
- Head-sensitive and link-language-sensitive expressions force re-evaluation and increase cache complexity.

## Test/Build Signals

- Expected diagnostics include self-linking targets, unresolved names containing `::`, invalid non-target link items, and unstable `$<LINK_LANGUAGE:...>` driven linker-language selection.
- Imported-target interface resolution, `INTERFACE_LINK_LIBRARIES_DIRECT` injection, external-object separation, and runtime CUDA/HIP library propagation are high-value generator-test cases.
- The file exposes many cache keys by configuration and head target, so multi-config and consumer-sensitive interface tests matter.
