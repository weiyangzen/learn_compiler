# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.10/hashtbl.mli
## Purpose
Mutable hash-table signature with both polymorphic operations and functorized typed tables.

## Important APIs/Data Structures
nested module/functor surface: `HashedType`, `S`, `Make` notable functions: `create`, `clear`, `add`, `copy`, `find`, `find_all`, `mem`, `remove`, `replace`, `iter`, `fold`, `length`

## Control Flow
Control flow is update-heavy: callers create a table, mutate buckets through `add`/`remove`/`replace`, query via `find`/`mem`, and traverse with `iter` or `fold`. The `Make` functor binds hashing/equality semantics up front. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends mainly on the OCaml core type system and any implementation module that realizes the declared surface.

## Integration Points
This file sits under the versioned `interfaces/3.10` snapshot tree, so its direct role is to preserve the public surface of `hashtbl` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Mutation, duplicate bindings, and polymorphic hashing all create behavioral sharp edges; the introduction of `length` and runtime symbol changes are significant for compatibility wrappers. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Within the listed snapshots, `3.10` is text-identical to `3.09` for this module, which is a strong stability signal. No later drift is visible inside the listed version slice for this module. No newer version is present in the listed work item, so this snapshot is the terminal comparison point here.
