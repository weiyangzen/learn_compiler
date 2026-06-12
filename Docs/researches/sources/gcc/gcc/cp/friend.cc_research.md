# Research: sources/gcc/gcc/cp/friend.cc

## Purpose
`friend.cc` implements C++ friend semantics for the front end: global-friend overrides, friend lookup checks, recording friend functions/classes, and parsing-time handling of complex friend declarations involving templates, nested classes, and namespace scope.

## Important APIs/Data Structures
- `static GTY(()) tree global_friend`: special scope treated as a universal friend, used by libcc1/GDB integration.
- Query/update helpers: `set_global_friend`, `is_global_friend`, `is_friend`.
- Recording helpers: `add_friend`, `make_friend_class`.
- Main friend-function handler: `do_friend`.
- Friend metadata lives on tree fields described in `cp-tree.h`, including `DECL_FRIENDLIST`, `CLASSTYPE_FRIEND_CLASSES`, `DECL_BEFRIENDING_CLASSES`, `DECL_WAITING_FRIENDS`, and related template-friend bookkeeping.

## Control Flow
- `set_global_friend` records a single session-wide privileged scope and asserts consistency if called repeatedly.
- `is_global_friend` first checks direct equality, then accepts specializations of the recorded global friend.
- `is_friend` answers access-control queries recursively:
  - if the supplicant is a function decl, it scans the class's `DECL_FRIENDLIST` by name and then by exact decl or specialization match;
  - if the supplicant is a type, it first accepts self-friendship, then scans `CLASSTYPE_FRIEND_CLASSES` for exact or template-specialization matches;
  - if no direct hit exists, it computes the supplicant's enclosing context and recursively asks whether the enclosing member class or function context is a friend.
- `add_friend` inserts a function decl into the owning class's friend list, warns on duplicates when requested, performs access checks for member contexts, registers class-template adjacency, and back-links befriending classes onto the function when the host type is non-dependent.
- `make_friend_class` normalizes and validates class-friend declarations. It computes template depth relationships, rejects invalid non-class or partial-specialization cases, resolves dependent member-template forms, warns on duplicates, and records the friend class/template in `CLASSTYPE_FRIEND_CLASSES` plus reverse links for non-dependent hosts.
- `do_friend` handles friend function declarations originating from parsing/grokking:
  - determines whether the named scope is a class or namespace,
  - marks the decl as a unique friend and rejects virt-specifiers,
  - computes template-depth relationships for enclosing class templates and member templates,
  - resolves class-member friends through `grokclassfn`, `check_classfn`, or `push_template_decl`,
  - resolves namespace-scope friends through `pushdecl`, `pushdecl_namespace_level`, and optional non-template-friend warning logic,
  - for specialization friends, runs `check_explicit_specialization`,
  - finally records the friend on `current_class_type` via `add_friend`.

## Dependencies
- Core front-end structures and access-control/template helpers from `cp-tree.h`.
- Semantic services such as `perform_or_defer_access_check`, `check_classfn`, `push_template_decl`, `lookup_member`, `check_explicit_specialization`, and `is_specialization_of_friend`.
- Generated GC support via `gt-cp-friend.h`.

## Integration Points
- Used by parsing and semantic-analysis code whenever the front end encounters `friend` declarations in class scope.
- Feeds access-control decisions through `is_friend`, affecting overload resolution and member accessibility checks elsewhere in the C++ front end.
- The `global_friend` escape hatch integrates specifically with libcc1/GDB use cases without disabling access control globally.
- Template-related logic coordinates with instantiation machinery by deferring some validity checks until template substitution time.

## Risks
- Friend semantics are sensitive to template depth accounting; mistakes in `friend_depth`, `class_template_depth`, or `template_member_p` can misclassify declarations or instantiate the wrong entity.
- `do_friend` spans parsing-time declaration introduction, namespace injection rules, and specialization matching; regressions can manifest as ODR issues, duplicate diagnostics, or wrong access-control answers.
- Recursive `is_friend` context walking intentionally applies DR 45 behavior for nested classes; altering that behavior would have broad language-compatibility impact.
- Duplicate-friend warnings are intentionally suppressed in some instantiation contexts, so changing `complain` behavior could create noisy or missing diagnostics.

## Test/Build Signals
- Warning paths for `OPT_Wredundant_decls` and `OPT_Wnon_template_friend` indicate direct diagnostics coverage.
- Comments reference standard wording (`[temp.friend]`, N1791, DR 45) and bug-sensitive template cases, implying the GCC testsuite likely contains focused language-conformance regressions around this file.
- Inclusion of `gt-cp-friend.h` shows friend metadata participates in GCC's GC/type-generation pipeline during builds.
