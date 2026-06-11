# Research: sources/binutils-gdb/gdb/cp-namespace.c

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/cp-namespace.c`
Purpose: C++-aware namespace and nested-symbol lookup support, including anonymous namespace handling, using-directive traversal, and base-class member lookup.

Important symbols/configuration:
- `cp_scan_for_anonymous_namespaces()` scans demangled names for `(anonymous namespace)` components and synthesizes `using` directives into the objfile’s local using-directive set.
- `cp_lookup_bare_symbol()`, `cp_lookup_symbol_in_namespace()`, `lookup_namespace_scope()`, and `cp_lookup_symbol_nonlocal()` form the main nonlocal lookup path.
- `cp_lookup_symbol_via_imports()` recursively applies `using` directives, tracks `searched` state to avoid cycles, and deduplicates matches with `symbol_map`.
- `cp_lookup_nested_symbol_1()` resolves `A::B` style nested names through static/global blocks and recursively through base classes.
- `cp_find_type_baseclass_by_name()` and `find_symbol_in_baseclass()` support inheritance-aware lookup.
- `maintenance_cplus_namespace()` is only a deprecated placeholder command.

Dependencies:
- Symbol/block lookup APIs, using-directive structures, demangled-name helpers from `cp-support.h`, type metadata, objfile interns, and language/scope information.

Integration role:
- Supplies the C++ language lookup behavior used during expression parsing and symbol resolution.
- Also explicitly supports Fortran reuse for module-like nested lookup in some paths.

Risks:
- Lookup behavior is intentionally heuristic in places and comments admit it is not fully C++-compliant.
- Import traversal can report ambiguity if different symbols collapse to distinct mangled identities after namespace processing.
- Anonymous namespace treatment is special-cased to keep lookup file-local.

Study notes:
- `cp_entire_prefix_len` and `cp_find_first_component` from `cp-support.c` are foundational helpers here.
- The distinction between direct namespace lookup and import-based lookup is important for reading call flow.
