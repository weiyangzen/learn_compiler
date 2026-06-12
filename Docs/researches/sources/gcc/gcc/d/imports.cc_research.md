# Research: sources/gcc/gcc/d/imports.cc

## Purpose
Builds GCC debug/import metadata for D modules and imported declarations by mapping frontend `Dsymbol` nodes to cached backend `tree` declarations.

## Important APIs/data structures
The file owns `static hash_map<Dsymbol *, tree> *imported_decls`, visitor `ImportVisitor`, and public function `build_import_decl(Dsymbol *d)`. `ImportVisitor` specializes symbol kinds such as `Module`, `Import`, aggregates, classes, enums, aliases, overload sets, and generic declarations, producing `IMPORTED_DECL`, `NAMESPACE_DECL`, or tree lists as appropriate.

## Control flow
`build_import_decl` lazily creates the cache, returns cached trees when present, otherwise sets `input_location`, dispatches the symbol through `ImportVisitor`, caches non-null results, and returns them. Within the visitor, alias-like nodes redirect to their targets, overload sets are expanded into vectors/lists, and unsupported symbol kinds intentionally produce no import tree.

## Dependencies
Depends on frontend symbol/type headers (`aggregate.h`, `declaration.h`, `enum.h`, `identifier.h`, `import.h`, `module.h`) plus GCC internals `tree.h`, `stringpool.h`, and `d-tree.h`.

## Integration points
Uses `Visitor` from `visitor.h` transitively through frontend headers. It also relies on backend builders such as `build_decl`, `build_import_decl`, `build_ctype`, `get_symbol_decl`, and `d_keep`. The result is intended for `debug_hook` imported-module/declaration reporting.

## Risks
This code only handles selected symbol classes and assumes semantic resolution has already produced usable target symbols/types. Missing cases lead to silent omission rather than hard failure, which may degrade debug/import metadata without affecting normal compilation.

## Test/build signals
Signals include stable imported-symbol debug information, correct module namespace declarations, correct alias/overload expansion, and reuse of cached import trees across repeated requests.
