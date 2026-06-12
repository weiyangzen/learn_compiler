# Research: sources/gcc/gcc/rtl-ssa/predicates.h

## Purpose
This header defines small predicate adapters used by RTL SSA scans to decide which defs or instructions to ignore during dependence and movement analysis. It provides the policy objects that templated walkers in `movement.h` and related code accept instead of hard-coding skip rules.

## Important APIs and data structures
- `ignore_nothing` is the baseline policy. Both `should_ignore_def` and `should_ignore_insn` always return `false`.
- `ignore_insn` derives from `ignore_nothing` and overrides `should_ignore_insn` to ignore exactly one instruction captured at construction time.
- `ignore_changing_insns` derives from `ignore_nothing`, stores `array_slice<insn_change *const>`, and promises to ignore every instruction being modified in a batch. Its constructor and method bodies are implemented inline in `member-fns.inl`.

## Control flow
- These types are intentionally branch-light. Each caller supplies one of them by value as a template argument to scanning code.
- `ignore_nothing` terminates the policy chain with "ignore nothing."
- `ignore_insn` reduces to a pointer equality check against `m_insn`.
- `ignore_changing_insns` delegates its actual control flow to the inline implementation in `member-fns.inl`, where it linearly scans the stored `insn_change` slice.

## Dependencies
- Uses RTL SSA types `def_info`, `insn_info`, `insn_change`, and `array_slice`.
- Designed to compose with templated scanners rather than via inheritance-based polymorphism. The inheritance from `ignore_nothing` is only for default behavior reuse.

## Integration points
- `movement.h` explicitly documents that its `IgnorePredicates` template parameter should provide the same interface as `ignore_nothing`; these classes are the concrete reference implementations.
- Batched transform code can pass `ignore_changing_insns` so that movement analysis reasons about the post-edit world instead of treating simultaneously changed instructions as hard obstacles.
- Single-instruction edits can use `ignore_insn` to exclude the instruction being moved or rewritten from access searches.

## Risks
- Because the interface is structural and nonvirtual, callers can supply any lookalike type. That is flexible but removes compile-time semantic guarantees beyond method signatures.
- `ignore_changing_insns` likely scales linearly with the number of pending changes. That is acceptable for small batches but can become a hidden cost if used as a generic membership test for large edit sets.
- Ignoring a def semantically also ignores all of its uses according to movement comments elsewhere. That is a strong assumption and can hide real dependencies if the caller's transform plan is incomplete.

## Test/build signals
- No direct tests are present in the subset.
- The main build signal is template instantiation success in code that uses these predicates.
- Behavioral validation comes indirectly from movement-analysis users; if ignore policies are wrong, the failures will show up as incorrect dependence reasoning rather than as isolated compile errors.
