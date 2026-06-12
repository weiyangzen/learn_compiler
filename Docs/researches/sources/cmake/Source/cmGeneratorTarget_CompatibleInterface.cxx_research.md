# Research: sources/cmake/Source/cmGeneratorTarget_CompatibleInterface.cxx

## Purpose

This file implements compatibility checking for target properties that propagate through link interfaces. It decides which properties are treated as boolean, string, numeric-minimum, or numeric-maximum compatibility requirements, validates that dependencies declare only user-defined compatibility properties, and computes the resolved value seen by a consuming target.

## Important APIs And Data Structures

- `GetCompatibleInterfaces`: lazily collects `COMPATIBLE_INTERFACE_*` property names from the link implementation closure.
- `IsLinkInterfaceDependent*Property`: tells callers whether a property participates in compatible-interface evaluation for a given config.
- `CheckPropertyCompatibility`: validates dependency declarations and rejects the same property appearing in multiple compatibility domains.
- `GetLinkInterfaceDependentBoolProperty`, `GetLinkInterfaceDependentStringProperty`, `GetLinkInterfaceDependentNumberMinProperty`, `GetLinkInterfaceDependentNumberMaxProperty`: compute resolved values.
- Internal helpers include `CompatibleType`, `checkPropertyConsistency`, `consistentProperty`, `getTypedProperty`, and `checkInterfacePropertyCompatibility`.

## Control Flow

The file first builds per-config sets of compatibility-governed property names from linked dependencies. During link information computation, `CheckPropertyCompatibility` walks `cmComputeLinkInformation::GetItems()`, validates that dependencies do not list built-in documented properties in `COMPATIBLE_INTERFACE_*`, and rejects ambiguous declarations where one property appears in multiple compatibility categories.

Resolved-value queries then traverse the target plus its link implementation closure. The code compares the target's explicit property value, any value implied by prior link-library evaluation, and each dependency's `INTERFACE_<prop>` value. Boolean and string values must agree exactly; numeric values are merged by min/max rules. On conflict, the code emits generation errors and reports property-origin traces.

## Dependencies

Primary dependencies are `cmComputeLinkInformation`, `cmGeneratorExpression`, `cmLocalGenerator`, `cmSystemTools`, `cmStringAlgorithms`, `cmValue`, and target/property helpers from `cmGeneratorTarget`. The implementation also inspects the CMake help tree under `Help/prop_tgt/` to distinguish documented built-ins from user-defined properties.

## Integration Points

- `GetLinkInformation()` in `cmGeneratorTarget_Link.cxx` calls `CheckPropertyCompatibility`.
- Property-origin reporting feeds CMake's debug/diagnostic output.
- Consumers asking for resolved `POSITION_INDEPENDENT_CODE`, `AUTOUIC_OPTIONS`, or custom compatibility properties eventually route through these helpers.

## Risks

- Compatibility semantics depend on target type and closure contents; object and interface libraries are explicitly excluded from some checks.
- Numeric parsing uses `strtol`; malformed numeric interface values become hard generate-time errors.
- The logic mixes explicit values, implied values, and transitive interface values, so ordering and policy interactions can be subtle.

## Test/Build Signals

- Expected failures include duplicate compatibility-domain declarations, built-in properties named in `COMPATIBLE_INTERFACE_*`, and conflicting `INTERFACE_<prop>` values across dependencies.
- Numeric-min/max behavior and `POSITION_INDEPENDENT_CODE` generator-expression evaluation are distinct regression paths.
- Diagnostics include detailed origin reports, so tests can validate both failure and explanation quality.
