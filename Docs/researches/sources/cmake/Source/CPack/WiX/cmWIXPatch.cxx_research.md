# Research: sources/cmake/Source/CPack/WiX/cmWIXPatch.cxx

## Purpose
Implements application of user-supplied WiX XML patch fragments loaded from `CPACK_WIX_PATCH_FILE`.

## Important APIs/Data Structures
- `LoadFragments()` parses a patch file into the internal fragment map.
- `ApplyFragment()` matches an id, applies fragment attributes to the current writer element, emits child nodes, then erases the fragment.
- `ApplyElementChildren()` and `ApplyElement()` recursively replay parsed patch nodes into a `cmWIXSourceWriter`.
- `CheckForUnappliedFragments()` reports any fragment ids that never matched emitted WiX ids.

## Control Flow
Patch files are loaded up front by the main generator. During source emission, specific ids are offered to `ApplyFragment()`. Applied fragments are removed from the map so the final check can detect unused ids.

## Dependencies
Uses the parsed node tree from `cmWIXPatchParser` and writes through `cmWIXSourceWriter`.

## Integration Points
Invoked throughout WiX generation for product-level fragments, feature ids, directory ids, component ids, and file ids.

## Risks
Patch semantics are id-driven and one-shot. If emitted ids change or user fragments target the wrong ids, patches silently do nothing until the final unapplied-fragment check. Attribute/child injection can also produce structurally valid but semantically conflicting WiX XML.

## Test/Build Signals
Good integration-test target: load patch files, inspect emitted XML for injected attributes/elements, and verify unmatched fragment ids fail the run.
