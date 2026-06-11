# Research: sources/bpf-next/rust/kernel/num/bounded.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/num/bounded.rs`
- Purpose: defines `Bounded<T, const N: u32>`, a `#[repr(transparent)]` integer wrapper that statically or dynamically enforces “value fits in N bits”, mainly for bitfields and narrow integer domains.
- Important symbols: `fits_within!`/`fits_within`, `impl_const_new!` for compile-time constructors, unsafe `__new` invariant gate, runtime `try_new`, optimization-based `from_expr`, shape-changing ops `extend`/`try_shrink`/`cast`/`shr`/`shl`, and `TryIntoBounded`.
- Dependencies/integration: relies on `kernel::num::Integer`, kernel assertion macros (`const_assert!`, `build_assert!`), `Zeroable`, and extensive trait impls so `Bounded` interoperates with primitive ints, formatting, arithmetic, and comparisons without exposing unchecked construction.
- Risks: soundness depends on all instances flowing through `__new`; `cast` and primitive conversions use `unwrap_unchecked()` under trait-bound proofs, so any mismatch in `Integer` semantics or size-rule traits would become UB. `from_expr` also explicitly depends on compiler optimization/proof strength, so it is intentionally less robust than `new`.
- Study notes: the `AtLeastXBits`/`FitsInXBits` marker-trait ladders are a workaround for missing `generic_const_exprs`; they encode infallible conversion rules at the type level. `Deref` rechecks invariants and uses `unreachable_unchecked()` to help optimization.
