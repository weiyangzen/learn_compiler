# Research: sources/gcc/gcc/c-family/c-ada-spec.cc

## Purpose
`c-ada-spec.cc` implements GCC's `-fdump-ada-spec` support for C and C++ front ends. It walks declarations and preprocessor artifacts from a single source file, rewrites them into Ada syntax, and emits `.ads` package specs with imports, translated macros, and type/function declarations.

## Important APIs/data structures
- Exported entry points:
  - `collect_ada_nodes(tree, const char *)`
  - `collect_source_ref(const char *)`
  - `dump_ada_specs(void (*)(const char *), int (*)(tree, cpp_operation))`
- Core file-scope state:
  - `static int (*cpp_check)(tree, cpp_operation)` for C++ semantic queries delegated to the caller
  - `static tree *to_dump` and `static int to_dump_count` for deferred declaration collection
  - `static const char *current_source_file`
  - `static struct with *withs`, `withs_max`, `with_len` for generated Ada `with` clauses
  - `static const char **source_refs`, `source_refs_used`, `source_refs_allocd` for source files queued for emission
  - `static bitmap dumped_anonymous_types` and `static htable_t *overloaded_names` for deduplication/naming support
- Notable internal helpers/data structures:
  - macro translation: `macro_length`, `dump_ada_macros`, `handle_escape_character`, `dump_number`, `is_cpp_float`
  - ordering: `decl_sloc`, `compare_location`, `compare_node`, `compare_comment`, `compare_macro`
  - Ada package/import management: `append_withs`, `reset_ada_withs`, `dump_ada_withs`, `get_ada_package`
  - declaration rendering: `dump_ada_declaration`, `dump_ada_node`, `dump_ada_structure`, `dump_ada_methods`, `dump_ada_import`, `dump_nested_types`
  - naming conflict support: reserved-word tables, duplicate-name tables, overloaded-name hash table
- `enum cpp_operation` values from the header drive callback-based C++ queries such as template-ness, abstraction, constructor/destructor classification, and triviality.

## Control flow
- `collect_source_ref()` gathers unique source-file pointers into `source_refs`.
- For each source file, front-end code calls `collect_ada_nodes()` to append relevant declarations into the `to_dump` buffer. The function filters out undeclared builtins and namespaces and only accepts declarations whose source location matches the requested file.
- `dump_ada_specs()` is the top-level driver:
  - initializes bitmap storage,
  - builds the overloaded-name table,
  - iterates over all queued source files,
  - allocates `dumped_anonymous_types` per file,
  - dispatches to `dump_ads()`,
  - tears down global tables at the end.
- `dump_ads()` performs one-file emission:
  - derives an Ada package name and `.ads` filename,
  - opens the output file,
  - dumps translated macros from the preprocessor state,
  - resets `with` clauses,
  - calls a frontend callback to collect all declarations for that file,
  - stores the `cpp_check` callback,
  - calls `dump_ada_nodes()` to render comments and declarations,
  - writes Ada 2012 pragmas, accumulated `with` clauses, the package body text, and trailer pragmas.
- `dump_ada_nodes()` sorts declarations and comments by source location, then interleaves them so comments stay near related declarations. After printing, it clears `TREE_VISITED` recursively and frees the `to_dump` buffer.
- `dump_ada_declaration()` is the main dispatcher for declaration kinds. It handles typedef/subtype rewriting, forward declarations, records/unions, arrays, functions, methods, variables, constructor/destructor/operator renaming, import pragmas, and several skip rules for unsupported or internal-only entities.
- Macro emission in `dump_ada_macros()` filters to user macros from the current file, rejects unsupported token forms such as stringify/paste or variadics, translates token spellings to Ada syntax, sorts by source location, and emits either object-like or procedure/function-like Ada forms.

## Dependencies
- Includes GCC core/frontend headers such as `tree.h`, `fold-const.h`, `c-pragma.h`, `diagnostic.h`, `attribs.h`, `bitmap.h`, `stringpool.h`, and `pretty-print` support via the companion header.
- Relies heavily on global preprocessor state through `parse_in`, `cpp_forall_identifiers`, `cpp_get_comments`, token spell/interpretation helpers, and comment tables.
- Depends on GCC tree and location APIs for declaration traversal, sorting, source mapping, and `TREE_VISITED` marking.
- Uses heap and vector helpers such as `XALLOCAVEC`, `XNEWVEC`, `XRESIZEVEC`, `reconcat`, and `xstrdup`.
- C++-specific behavior is intentionally delegated through the `cpp_check` callback instead of directly depending on C++ frontend internals.

## Integration points
- This file is the implementation behind the public interface declared in `c-ada-spec.h`.
- C and C++ front ends integrate by:
  - queueing source files with `collect_source_ref`,
  - supplying a `collect_all_refs` callback that populates `to_dump`,
  - optionally supplying a `cpp_check` callback to answer C++ semantic queries.
- The generated Ada specs depend on `Interfaces.C` unconditionally and add more `with` clauses as names/types require them.
- Preprocessor comments and macros are integrated into the emitted Ada package, so consumers get more than just declarations.

## Risks
- The implementation keeps significant mutable global state (`to_dump`, `withs`, `source_refs`, `cpp_check`, `current_source_file`, `packed_layout`, `bitfield_used`). It is not reentrant and would be fragile under parallel or nested use.
- Some deduplication uses pointer identity rather than string equality, for example `collect_source_ref()` and several source-file comparisons. That works only if filename storage is canonicalized upstream.
- Unsupported macros are silently skipped when token patterns do not map cleanly to Ada. This preserves generation but can yield incomplete bindings.
- Packed layouts and bitfields are only approximated, with explicit warnings and Ada `Pack`/`Alignment` annotations. Layout-sensitive interop can still be wrong.
- The code mutates `TREE_VISITED` on shared GCC trees and later clears it. Incorrect traversal balance would leak visitation state into other compiler passes.
- Name rewriting for overloaded or reserved identifiers is heuristic and platform-sensitive, so clashes can still escape in unusual headers.

## Test/build signals
- Build success validates wide header/API coupling, especially against GCC tree, preprocessor, and pretty-printer internals.
- Functional signals come from `-fdump-ada-spec` regression tests that compare emitted `.ads` content for C and C++ headers, including comments, macros, records, methods, constructors, and imports.
- The explicit warnings around packed layout and skipped constructs suggest negative tests are important: unsupported macros, anonymous/nested types, abstract C++ classes, overloaded names, and union/bitfield layouts.
- Because output filenames and package names are derived from source paths, filesystem-path regression coverage matters in addition to semantic declaration coverage.
