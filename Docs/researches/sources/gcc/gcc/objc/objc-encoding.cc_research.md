# Research: sources/gcc/gcc/objc/objc-encoding.cc

## Purpose
`objc-encoding.cc` implements GCC Objective-C type encodings for method signatures, `@encode()`, field metadata, and Objective-C 2 property attributes. It is shared by both GNU and NeXT runtime emitters and contains compatibility branches for runtime-specific historical encoding behavior.

## Important APIs/data structures
- Encoding workspace: a single `obstack` (`util_obstack`) plus `util_firstobj` checkpoint used to accumulate encoding strings and reset after each public call.
- Public entry points: `objc_encoding_init`, `encode_method_prototype`, `objc_build_encode_expr`, `encode_field_decl`, and `objc_v2_encode_prop_attr`.
- Global mode flag: `generating_instance_variables`, used to switch between method encoding and richer ivar encoding.
- Core helpers:
  - `objc_method_parm_type` unwraps method parameter nodes to real types.
  - `objc_encoded_type_size` computes ABI size contributions for parameter offset emission.
  - `encode_type_qualifiers`, `encode_pointer`, `encode_array`, `encode_vector`, `encode_aggregate_fields`, `encode_aggregate_within`, `encode_type`, `encode_gnu_bitfield`, `encode_next_bitfield`, and `encode_field`.

## Control flow
- `objc_encoding_init()` initializes the shared obstack once.
- `encode_method_prototype()` emits qualifier codes, return type encoding, computes total stack/argument offsets, appends `self`/`_cmd` offsets, then emits each user argument encoding plus offset. Unknown parameter sizes produce an error but still terminate the encoding buffer to avoid crashing downstream.
- `objc_build_encode_expr()` encodes a type into the obstack, null-terminates it, wraps the bytes with `my_build_string`, and resets the obstack.
- `encode_type()` is the main dispatcher. It handles integer, enum, real, void, boolean, array, pointer/reference, record, union, function, complex, and vector types, delegating to specialized helpers and applying GNU-vs-NeXT compatibility rules.
- Pointer and aggregate encoding are the most conditional paths:
  - `encode_pointer()` recognizes Objective-C object/class/selector pointer spellings and `char *` special cases.
  - `encode_aggregate_within()` decides whether to inline fields based on runtime, pointee context, recursion depth, and `generating_instance_variables`.
  - `encode_aggregate_fields()` optionally emits ivar names for non-pointed-to structures in ivar mode.
- Bit-field encoding diverges by runtime: NeXT uses width-only `bN`; GNU includes position, base type code, and size.
- `objc_v2_encode_prop_attr()` builds Objective-C 2 property attribute strings beginning with `T<encoded-type>`, then appends flags for readonly/copy/retain/dynamic/non-atomic/custom getter/custom setter/backing ivar.

## Dependencies
- GCC tree/type machinery, stringpool, storage layout, and obstack support.
- Objective-C frontend declarations/macros from `objc-act.h`.
- Runtime-shared string constructor helpers from `objc-runtime-shared-support.h`.
- Objective-C++ support path via `objcp-decl.h` when `OBJCPLUS` is enabled.
- Global runtime selection flags such as `flag_next_runtime`.

## Integration points
- Both runtime ABI source files include this implementation’s API to generate type strings for selectors, methods, ivars, protocols, and property metadata.
- `objc_v2_encode_prop_attr()` directly consumes `PROPERTY_*` accessors defined in `objc-act.h`.
- `encode_method_prototype()` feeds runtime selector/type tables and method descriptor emission.
- `encode_field_decl()` and ivar mode support runtime metadata templates that need field encodings.

## Risks
- The file is stateful: one global obstack and one mutable mode flag mean callers must use it in disciplined, non-overlapping ways.
- Numerous historical compatibility branches for NeXT/gcc-3.3 behavior make the encoding rules difficult to reason about and easy to regress.
- Aggregate inlining uses heuristics based on already-emitted characters and recursion depth, which is compact but brittle.
- Several error paths intentionally keep going after diagnostics to avoid ICEs, so malformed inputs may produce placeholder encodings.

## Test/build signals
- No dedicated tests are present in the file.
- Build signals are the successful compilation of this unit in both Objective-C and Objective-C++ modes and successful linkage of runtime emitters that depend on its API.
- Runtime-specific branches (`flag_next_runtime`) imply the effective validation surface should include both GNU and NeXT metadata-generation paths.
