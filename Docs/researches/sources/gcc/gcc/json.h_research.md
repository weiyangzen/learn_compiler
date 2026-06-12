# Research: sources/gcc/gcc/json.h

## Purpose
`json.h` declares GCC's JSON DOM model, typed property helpers, JSON Pointer ancestry token support, and the core virtual interface for printing, cloning, and runtime kind inspection.

## Important APIs/Data Structures
- `enum kind` distinguishes all supported JSON node categories: object, array, integer, float, string, true, false, and null.
- `namespace json::pointer::token` models one step in a JSON Pointer path, storing either a parent/member or parent/index relation.
- `template <typename Traits> struct property` and aliases such as `string_property`, `integer_property`, `bool_property`, and `enum_property` provide type-safe object property access patterns.
- `class value` is the polymorphic base with:
  - `get_kind`
  - `print`
  - `clone`
  - debug dump helpers
  - dyn-cast helpers
  - `compare`
  - pointer-token state and `print_pointer`
- `class object` stores a hash map of key to value plus an insertion-order vector of keys.
- `class array` stores an ordered `auto_vec<value *>`.
- Scalar classes are `float_number`, `integer_number`, `string`, and `literal`.
- Template specializations of `is_a_helper` provide GCC-style type queries for JSON node pointers.

## Control Flow
- The header establishes ownership conventions used by the implementation:
  - `object::set(value *)` and `array::append(value *)` take ownership;
  - template overloads accept `std::unique_ptr` and release ownership into those raw-pointer sinks.
- Typed property helpers move schema-ish decisions to compile time; for example, `set_enum` serializes through `enum_traits`, while `maybe_get_enum` checks that the stored JSON member is a string before decoding.
- Pointer-token storage on every `value` implies that ancestry is tracked as values are inserted into objects and arrays.

## Dependencies
- Includes `label-text.h` and relies on GCC support types such as `hash_map`, `auto_vec`, `pretty_printer`, and `is_a_helper`.
- Exposes interfaces that require downstream code to include GCC tree/container/pretty-print infrastructure transitively through normal compiler headers.

## Integration Points
- Implemented by `json.cc`.
- Consumed by `json-parsing.h/.cc` for construction of parsed trees.
- Consumed by `json-pointer-parsing.h/.cc` for pointer traversal and diagnostics.
- The property and enum-traits helpers are designed for GCC subsystems that want light schema enforcement when constructing JSON objects.

## Risks
- Ownership uses raw pointers at the core container boundary, so misuse outside the helper templates can leak or double-free.
- `object` preserves insertion order separately from lookup storage, which improves determinism but increases bookkeeping complexity.
- `string` stores UTF-8 as a mutable owned `char *` plus explicit length, so callers need to respect both NUL-terminated and length-aware semantics.
- `enum_traits` is only a declaration template; users must provide specializations or they will fail at compile or link time.

## Test/Build Signals
- The header exposes a broad but cohesive API surface and is heavily exercised by `json.cc` and `json-parsing.cc` selftests.
- The `is_a_helper` specializations are a build-time signal that this DOM is intended to participate in GCC's existing RTTI-lite casting style.
