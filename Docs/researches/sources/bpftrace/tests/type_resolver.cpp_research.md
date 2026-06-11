# Research: sources/bpftrace/tests/type_resolver.cpp

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/bpftrace/tests/type_resolver.cpp`
Purpose: end-to-end tests for bpftrace’s type resolution pass, covering variable/map promotion, `typeof`, `typeinfo`, comptime evaluation, unary/binary ops, casts, macro behavior in type contexts, and for-loop scoping. Key helpers are `TypeResolverHarness::test()` for constructing a pass pipeline and extracting `ast::TypeMap`, plus `var_type()`, `map_val_type()`, and `map_key_type()` for querying resolved types from the AST without structural matchers.

Dependencies: parser and AST passes (`CreateParsePass`, macro expansion, clang parse, literal folding, builtins, map sugar, named params, type resolver), mock `BPFtrace`, `TypeMap`, and `CollectNodes`. Integration role: this is the main regression suite for the type graph and promotion rules, especially cross-node propagation between variables, maps, records, tuples, castable map types like `sum_t`, and lock semantics introduced by `typeinfo`/`sizeof`.

Risks/study notes: the file is effectively executable spec for the resolver; changes in promotion, locking, or diagnostics will ripple broadly here. Pay attention to cases asserting referenced variables/maps do not resize when a container type widens, and to error-only tests where success depends on exact diagnostic timing rather than only final type state.
