# Research: sources/gcc/gcc/c/c-objc-common.h

## Purpose
`c-objc-common.h` is the shared language-hook configuration header for the C and Objective-C frontends. Rather than containing executable logic, it binds generic `LANG_HOOKS_*` extension points to C-family implementations and assembles the shared attribute table used by both frontends.

## Important APIs/data structures
- Declares `extern void c_register_features();`, implemented in `c-objc-common.cc`.
- Defines a large set of `LANG_HOOKS_*` macro overrides, including:
  - initialization and option handling hooks
  - diagnostics hooks
  - parsing and decl-completion hooks
  - builtin registration hooks
  - type and alias hooks
  - gimplification hooks
  - OpenMP hooks
  - tree inlining and dump hooks
- `static const scoped_attribute_specs *const c_objc_attribute_table[]`
  - Aggregates `std_attribute_table`, `c_common_gnu_attribute_table`, `c_common_clang_attribute_table`, and `c_common_format_attribute_table`.

## Control flow
There is no runtime control flow in the usual sense; the header affects control flow indirectly by determining which functions GCC’s language-independent core will call for C and Objective-C frontends.

The effective flow is:
1. A frontend source file includes this header before instantiating `LANG_HOOKS_INITIALIZER`.
2. The macro overrides replace default hook slots with C-family implementations.
3. At compile time, the generated `lang_hooks` object captures those bindings.
4. During compiler execution, the language-independent core dispatches through those function pointers.

Notable policy choices encoded here:
- `LANG_HOOKS_GETDECLS` is set to `hook_tree_void_null` because the C frontend’s scope structure does not match the generic expectation; the comment notes this also implies the frontend must provide its own `write_globals`.
- `LANG_HOOKS_EMITS_BEGIN_STMT` is hard-coded to `true`.
- Both `LANG_HOOKS_OMP_CLAUSE_COPY_CTOR` and `LANG_HOOKS_OMP_CLAUSE_ASSIGN_OP` map to `c_omp_clause_copy_ctor`.

## Dependencies
- The header assumes many symbols from the broader C-family frontend are visible at inclusion sites, such as `c_common_*`, `c_*`, standard attribute tables, and OpenMP helpers.
- It depends on the `LANG_HOOKS_*` macro framework provided by GCC’s language hook headers.
- `scoped_attribute_specs` and the referenced attribute tables come from shared attribute infrastructure.

## Integration points
- Included by `c-lang.cc` for GNU C and by the Objective-C frontend counterpart to share a common baseline hook table.
- The attribute table feeds generic attribute handling so both frontends recognize standard, GNU, Clang, and format-related attributes.
- OpenMP lowering and parsing integration depends on the hook mappings defined here.
- Diagnostics, parsing, type compatibility, alias analysis, gimplification, and debug info all route through this header’s hook assignments.

## Risks
- Because the file is macro-heavy, inclusion order matters; missing prerequisite declarations at the inclusion site can produce opaque compile errors.
- Hook misbinding is easy to introduce during refactors because the header has no executable tests of its own.
- Comments indicate deliberate divergence from generic frontend expectations (`GETDECLS` disabled); callers that assume default hook behavior can break when reused with C/ObjC.
- Sharing one hook set across C and Objective-C means changes here must be validated against both frontends, not just C.

## Test/build signals
- Strong compile-time signal: hook names and attribute table symbols must resolve correctly wherever `LANG_HOOKS_INITIALIZER` is instantiated.
- Runtime signal is broad rather than local; regressions would appear as wrong hook dispatch in parsing, diagnostics, OpenMP handling, attribute recognition, or gimplification.
- Cross-frontend coverage matters because the header is shared infrastructure for both C and Objective-C.
