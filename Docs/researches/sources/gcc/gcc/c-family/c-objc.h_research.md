# Research: sources/gcc/gcc/c-family/c-objc.h

## Purpose

This header defines the shared Objective-C / Objective-C++ interface that the generic C and C++ front ends use. It centralizes ObjC-specific enums, parsed property-attribute metadata, and the function contracts that either real ObjC front ends or stub implementations must provide.

## Important APIs/data structures

- `enum objc_ivar_visibility_kind`: ivar visibility states (`protected`, `public`, `private`, `package`).
- `enum objc_property_attribute_group`: exclusion-group keys used to validate property attribute combinations.
- `enum objc_property_attribute_kind`: encoded property attribute identifiers, each combining a unique value with its group key.
- `struct property_attribute_info`:
  - stores parsed attribute name and optional getter/setter identifier,
  - records source location,
  - carries the encoded attribute kind,
  - tracks whether parsing already detected a local syntax error,
  - exposes `group()` to recover the exclusion group from the encoded kind.
- `objc_prop_attr_kind_for_rid(enum rid)`: maps parser keywords to ObjC property attribute kinds.
- Large entry-point surface for ObjC/ObjC++ operations such as message construction, class/category/protocol declarations, method definitions, exception forms, property declarations, property references, and finish hooks.
- Reverse-call hooks from ObjC code into C/C++ front ends:
  - `objc_get_current_scope()`
  - `objc_mark_locals_volatile(void *)`

## Control flow

The header itself has almost no runtime behavior; its main logic is the `property_attribute_info` constructor and `group()` helper. The operational flow it supports is:

1. C or C++ parsing recognizes Objective-C syntax or mixed-language constructs.
2. The parser maps keywords to ObjC property attributes, accumulates `property_attribute_info` objects, and calls the relevant `objc_*` entry points.
3. The ObjC frontend implementation performs semantic analysis, AST construction, rewriting, and diagnostics.
4. Where ObjC code needs scope services from the host frontend, it calls back through `objc_get_current_scope` and `objc_mark_locals_volatile`.

The comment explicitly states that C/C++-facing ObjC functions must have corresponding stubs in `stub-objc.cc`, making this header a cross-language contract.

## Dependencies

- GCC core node types such as `tree` and `location_t`.
- `rid` keyword identifiers for property-attribute mapping.
- GCC `vec<property_attribute_info *>` for property declaration parsing.
- Garbage-collection annotations (`GTY`) on Objective-C enums.

## Integration points

- Shared by the C and C++ parsers when Objective-C or Objective-C++ syntax is enabled.
- Binds generic front ends to the Objective-C semantic implementation through dozens of `objc_*` hooks.
- Requires matching no-op or fallback implementations in `stub-objc.cc` when the ObjC frontend is absent.
- Supports semantic phases beyond parsing: type comparison, overload rewriting, property lowering, exception handling, synchronization, foreach loops, and final function cleanup.

## Risks

- This is a high-friction interface boundary: a signature mismatch between this header and `stub-objc.cc` or the real ObjC frontend will fail at build or link time.
- Property attributes encode both identity and exclusion-group metadata in one enum value. Any extension must preserve masking rules (`OBJC_PROPATTR_GROUP_MASK`) and validation assumptions elsewhere.
- `property_attribute_info` intentionally allows partially parsed/erroneous attributes (`parse_error`), so downstream code must not assume every record is semantically valid.
- Because many hooks return or mutate `tree` nodes, subtle ABI or semantic drift can propagate widely across language modes.

## Test/build signals

- No local tests are present in the header.
- The clearest build signal is whether C, C++, Objective-C, and Objective-C++ modes all compile and link with matching declarations/stubs.
- Regression coverage would typically come from ObjC parser/semantic tests, especially property attributes, messaging, exception forms, and mixed-language interoperability.
