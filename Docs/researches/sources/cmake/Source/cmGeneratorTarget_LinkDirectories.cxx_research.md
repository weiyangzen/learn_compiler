# Research: sources/cmake/Source/cmGeneratorTarget_LinkDirectories.cxx

## Purpose

This file computes the final link-directory list for a target. It combines the target's own `LINK_DIRECTORIES` entries with transitive `INTERFACE_LINK_DIRECTORIES`, applying policy-governed validation and returning a deduplicated, ordered result.

## Important APIs And Data Structures

- `GetLinkDirectories(std::vector<std::string>&, ...)`: convenience wrapper that strips backtraces.
- `GetLinkDirectories(config, language)`: cached generator-time query returning `std::vector<BT<std::string>>`.
- `processLinkDirectories`: validates, normalizes, deduplicates, and optionally logs entries.
- `LinkDirectoriesCache` is keyed by configuration plus `-device` suffix when device linking is active.

## Control Flow

The public getter checks the cache, builds a generator-expression context and DAG checker, evaluates `LinkDirectoriesEntries`, and adds `INTERFACE_LINK_DIRECTORIES` through `AddInterfaceEntries`. The usage mode for propagated interface data depends on CMP0099: NEW uses link usage, older behavior uses compile usage.

`processLinkDirectories` then enforces absolute-path requirements. Relative paths from interface targets are always fatal; relative paths from the consuming target are handled according to CMP0081: ignored under OLD, warned under WARN, and fatal under NEW. Valid paths are normalized to Unix slashes and inserted once in order.

## Dependencies

The code depends on `cmEvaluatedTargetProperty`, `cmGenExContext`, `cmGeneratorExpressionDAGChecker`, `cmLinkItem`, `cmLocalGenerator`, `cmPolicies`, `cmSystemTools`, and debug logging through `cmake`.

## Integration Points

- Uses `LinkDirectoriesEntries` stored on `cmGeneratorTarget`.
- Shares the `AddInterfaceEntries` transitive-property mechanism with include directories and options.
- Device-link state from `cmGeneratorTarget` affects caching and callers.

## Risks

- Policy-sensitive relative-path handling means the same project can pass or fail depending on CMP0081/CMP0099.
- Since interface link directories are transitive, one bad dependency path can break unrelated consumers at generate time.

## Test/Build Signals

- `CMAKE_DEBUG_TARGET_PROPERTIES=LINK_DIRECTORIES` enables observable debug output.
- Regression cases should cover relative paths from direct targets versus interface targets, policy transitions, and device-link cache separation.
- Deduplication and path normalization are visible in generated link lines.
