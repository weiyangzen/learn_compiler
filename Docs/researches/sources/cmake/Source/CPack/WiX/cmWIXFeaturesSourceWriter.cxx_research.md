# Research: sources/cmake/Source/CPack/WiX/cmWIXFeaturesSourceWriter.cxx

## Purpose
Implements the WiX feature-fragment writer that mirrors CPack component/group structure into MSI feature XML.

## Important APIs/Data Structures
- `CreateCMakePackageRegistryEntry()` emits an HKLM registry component keyed by upgrade GUID.
- `EmitFeatureForComponentGroup()` recursively emits nested group features.
- `EmitFeatureForComponent()` emits individual component feature nodes with required/hidden/default-level semantics.
- `EmitComponentRef()` links emitted file/directory/shortcut components into features.

## Control Flow
Feature generation is recursive for groups, then flat for components inside a group or root. Patch fragments are applied to each generated feature id before child recursion or closure.

## Dependencies
Uses generic `cmCPackComponent` and `cmCPackComponentGroup` metadata, patch application, and the base WiX writer.

## Integration Points
Driven by `cmCPackWIXGenerator` for `features.wxs`, and receives component refs from file and shortcut generation stages.

## Risks
Feature ids encode CPack names directly (`CM_G_...`, `CM_C_...`), so naming stability matters for patches and downstream MSI behavior. Registry entry creation assumes machine-wide package registration.

## Test/Build Signals
Needs integration tests around component/group trees, hidden/required components, and patch-fragment targeting.
