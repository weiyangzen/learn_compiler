# Research: sources/gcc/gcc/algol68/a68-low-unions.cc

## Purpose
This file implements the front end’s concrete runtime representation for Algol 68 unions and provides helpers to construct, inspect, and translate those values during lowering.

## Important APIs/Data Structures
The file documents the representation explicitly: a union value is `{ overhead%, value% }`, where `overhead%` selects the active alternative in a C/GCC union stored in `value%`.
`a68_union_contains_mode`, `a68_united_mode_index`, and `a68_union_translate_overhead` operate on union mode packs.
`a68_union_overhead`, `a68_union_set_overhead`, `a68_union_cunion`, and `a68_union_alternative` operate on the lowered GCC value layout.
`a68_get_union_skip_tree(MOID_T *m)` builds the default union SKIP by selecting the first alternative and storing that alternative’s SKIP.
`a68_union_value(MOID_T *mode, tree exp, MOID_T *exp_mode)` builds a constructor for a concrete united value.

## Control Flow
Mode membership/index helpers linear-scan the union pack, resolving `EQUIVALENT` aliases and handling the special `STRING` versus `ROW CHAR` compatibility rule.
Representation helpers walk GCC `TYPE_FIELDS` chains to find the overhead field, the embedded C union field, and the alternative field by index.
Value construction first computes the active alternative index, then constructs the inner C union and outer wrapper constructor.

## Dependencies
This file depends on mode comparison/coercion helpers such as `a68_is_equal_modes` and on `a68_consolidate_ref` when inserting an alternative value.
It relies on the GCC record/union field order generated elsewhere from the same mode pack ordering.

## Integration Points
Deep-copy logic in `a68-low.cc` interrogates the overhead and active alternative using these helpers.
Coercion and balancing code in the moid subsystem depends on union pack semantics that this file realizes concretely at lowering time.
SKIP generation in `a68-low.cc` delegates union defaults to this file.

## Risks
The representation depends on a stable alignment between mode-pack order and GCC field order; a mismatch would misread or miswrite alternatives.
`a68_get_union_skip_tree` uses the first internal alternative, which the file notes corresponds to the last alternative as written in source, so source-order assumptions elsewhere can be misleading.

## Test/Build Signals
The file uses `gcc_unreachable` for impossible mode lookup failures, which acts as an internal integrity signal.
Runtime sanity is observed indirectly through correct uniting, selection, copying, and balancing of union-typed values.

