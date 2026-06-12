# Research: sources/gcc/gcc/cp/search.cc

## Purpose
`search.cc` is GCC C++ front-end infrastructure for traversing class hierarchies and resolving inheritance-sensitive semantics. Its responsibilities span:

- base-class lookup and ambiguity detection;
- access control across public/protected/private inheritance and friendship;
- member lookup over multiple-inheritance lattices;
- dynamic-cast hint generation;
- virtual override validation and pure-virtual collection;
- a set of reusable DFS/BFS walkers over `BINFO` graphs.

The file is effectively the front end’s class-hierarchy search engine.

## Important APIs and data structures
- `struct lookup_base_data_s`: state for `lookup_base()`, including target base type, desired offset, ambiguity flags, virtual-path requirements, and chosen `binfo`.
- `lookup_base()`: central base-resolution API. Returns a `BINFO`, `NULL_TREE`, or `error_mark_node`, and optionally reports a `base_kind`.
- `dcast_base_hint()`: computes the offset/publicness hint used by RTTI runtime dynamic-cast support.
- Access-control helpers:
  - `accessible_base_p()`
  - `accessible_p()`
  - `accessible_in_template_p()`
  - `friend_accessible_p()`
  - `protected_accessible_p()`
  - `access_in_type()`
- Member lookup helpers:
  - `lookup_member()`
  - `lookup_field()`
  - `lookup_fnfields()`
  - `lookup_member_fuzzy()`
  - `build_baselink()`
  - `adjust_result_of_qualified_name_lookup()`
- Hierarchy walkers:
  - `dfs_walk_all()`
  - `dfs_walk_once()`
  - `dfs_walk_once_accessible()`
- Override/polymorphism helpers:
  - `look_for_overrides()`
  - `look_for_overrides_here()`
  - `maybe_check_overriding_exception_spec()`
  - `get_pure_virtuals()`
- `struct lookup_field_info`: accumulates current member-lookup result, hiding state, and ambiguity candidates.

## Control flow
Base lookup starts in `lookup_base()`. It normalizes `t` into a complete/open type or `BINFO`, strips variants from `base`, and runs `dfs_walk_once()` using `dfs_lookup_base()`. The worker compares offsets when requested, filters by virtual inheritance when required, tracks whether the first hit came through a virtual path, and upgrades to ambiguity if multiple viable matches appear. After traversal, `lookup_base()` maps the result to `base_kind` and optionally performs accessibility checks with `accessible_base_p()`.

`dcast_base_hint()` reuses hierarchy traversal but only across accessible bases. `dfs_dcast_hint_pre/post()` track virtual-depth and compute the ABI hint values:

- nonnegative offset for one public non-virtual base;
- `-1`, `-2`, or `-3` for repeated/virtual/not-public cases.

Access control is two-stage. `access_in_type()` computes the best access for a declaration within each class in a hierarchy by postorder traversal and scratch use of `BINFO_ACCESS`. It combines direct declaration access, access-declarations, and inherited base access, choosing the most permissive reachable path. `accessible_p()` then decides whether the current scope or friends can use that member by walking accessible bases again with `dfs_walk_once_accessible()` and checking public/private/protected rules in `dfs_accessible_post()`.

Member lookup flows through `lookup_member()`. It chooses the starting `BINFO`, completes dependent/open class handling, and runs `dfs_walk_all()` with `lookup_field_r()`. The worker skips dependent bases, prunes hidden branches, pulls class bindings with `get_class_binding()`, and records either:

- a single best candidate and its `binfo`, or
- a chain of ambiguous candidates.

After traversal, `lookup_member()` reports ambiguity, optionally performs access checks on non-overloaded non-instance members, and wraps overloaded function results in a `BASELINK` using `build_baselink()`.

Override checking starts with `look_for_overrides()`, which descends polymorphic bases and delegates to `look_for_overrides_r()`. Once a matching virtual is found, `check_final_overrider()` validates covariant return rules, exception specifications, type attributes, `consteval` restrictions, transaction safety, deleted/final interactions, and marks invalid overriders.

The file also provides utility traversals for debug info propagation, field-accessor detection, conversion-function lookup in complex virtual hierarchies, and pure-virtual aggregation via `get_pure_virtuals()`.

## Dependencies
The implementation is tightly coupled to GCC’s C++ type graph and declaration model from `cp-tree.h`:

- `BINFO_*` inheritance nodes and metadata;
- binding lookup (`get_class_binding`);
- overload iteration (`ovl_iterator`);
- access/friendship predicates (`is_friend`, `purpose_member`);
- type comparison and conversion utilities (`same_type_p`, `cxx_types_compatible_p`, `can_convert_standard`, `compparms`);
- diagnostics (`error`, `inform`, `pedwarn`, `print_candidates`).

It also uses `spellcheck-tree.h` for fuzzy lookup support, `contracts.h` and `attribs.h` for attribute/contract-aware override checks, and `tree-inline.h` for tree helpers.

## Integration points
- Name lookup: `lookup_member`, `lookup_field`, `lookup_fnfields`, and qualified-name adjustment are directly consumed by C++ member access and overload resolution.
- RTTI/dynamic cast: `dcast_base_hint()` is an integration point used by RTTI lowering to optimize runtime `__dynamic_cast`.
- Access diagnostics: the access-control routines influence semantic validity and emitted diagnostics throughout the front end.
- Virtual dispatch/vtable analysis: override and pure-virtual routines feed class layout and semantic checks for polymorphic classes.
- Debug generation: `maybe_suppress_debug_info()` and `note_debug_info_needed()` coordinate class debug emission with vtable ownership.

## Risks
- Multiple inheritance semantics are subtle; ambiguity, hiding, and accessible-path computation depend on exact `BINFO` traversal rules.
- `BINFO_ACCESS` is reused as scratch state during access analysis, so traversal ordering and isolation assumptions are important.
- Virtual inheritance handling is split across several walkers (`dfs_walk_once`, `dfs_walk_once_accessible`, conversion lookup), creating room for inconsistent edge-case behavior.
- Override validation combines many language rules in one path; regressions could surface as incorrect acceptance or delayed diagnostics.
- Lookup behavior in dependent/open class contexts is partially specialized, so template-related edge cases are sensitive.

## Test/build signals
- The file contains broad diagnostic coverage for ambiguous members, inaccessible bases, invalid covariant returns, looser exception specifications, deleted/final override violations, and explicit-object virtual override misuse.
- Numerous `gcc_assert` and `gcc_checking_assert` calls protect assumptions about recursion, node kinds, and type contexts.
- Several routines are clearly designed for staged semantic processing, including template-aware access checks, deferred `noexcept` handling, and fuzzy lookup suggestions.
- Debug-info suppression and vtable-linked marking show that this file affects both semantics and emitted object/debug artifacts, so build validation should include both compile diagnostics and generated metadata behavior.
