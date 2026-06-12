# Research: sources/gcc/gcc/objc/objc-encoding.h

## Purpose
`objc-encoding.h` declares the Objective-C type-encoding API used by the frontend and runtime emitters to build method signatures, `@encode()` results, field encodings, and Objective-C 2 property attribute strings.

## Important APIs/data structures
- `objc_encoding_init()`: initializes the obstack-backed encoding workspace and must run before any encoding routine.
- `encode_method_prototype(tree method_decl)`: returns an identifier containing a method type signature string.
- `objc_build_encode_expr(tree type)`: implements `@encode(type)` by returning a string tree.
- `objc_v2_encode_prop_attr(tree property)`: produces the comma-delimited Objective-C 2 property attribute encoding.
- `encode_field_decl(tree field_decl)`: emits the type encoding for a single field declaration.
- `generating_instance_variables`: global mode flag controlling whether encoders include richer ivar-specific metadata such as embedded structure names.
- `OBJC_ENCODE_INLINE_DEFS` and `OBJC_ENCODE_DONT_INLINE_DEFS`: format controls for aggregate inlining behavior.

## Control flow
This header defines only the API surface. Typical flow is:
- frontend initialization calls `objc_encoding_init()`;
- semantic/runtime code calls one of the encoding entry points;
- implementations use `generating_instance_variables` plus the format constants to choose method-style versus ivar-style detail levels.

## Dependencies
- Uses GCC `tree` nodes as the only public data type.
- Depends on Objective-C declaration conventions from `objc-act.h`, especially property and method tree layouts.

## Integration points
- Included by both GNU and NeXT runtime ABI implementation files to populate selector/type tables, field metadata, constant strings, and property metadata.
- Included by `objc-encoding.cc`, which provides the implementation.
- The global `generating_instance_variables` flag is shared state visible to any caller building ivar metadata.

## Risks
- The API exposes mutable global mode (`generating_instance_variables`) rather than passing an explicit context, which makes nested or future concurrent use error-prone.
- Callers must remember to initialize the encoder first; the contract is documented but not enforced by the type system.
- Return types are GCC `tree` identifiers/strings, so misuse can be subtle if callers assume plain C strings.

## Test/build signals
- No direct tests or build rules appear here.
- The header is small and pure-declarative; successful compilation of `objc-encoding.cc` and runtime ABI units is the immediate build signal.
