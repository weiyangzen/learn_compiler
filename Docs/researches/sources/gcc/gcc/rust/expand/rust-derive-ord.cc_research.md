# Research: sources/gcc/gcc/rust/expand/rust-derive-ord.cc

## Purpose
Implements both builtin `Ord` and `PartialOrd` derives through a single parameterized visitor that changes only the trait path and return type strategy.

## Important APIs/Data Structures
- `DeriveOrd::Ordering`: distinguishes total vs partial ordering.
- `fn(ordering)` and `trait(ordering)`: map mode to method/trait names (`cmp` vs `partial_cmp`, `Ord` vs `PartialOrd`).
- `cmp_call(self_expr, other_expr)`: trait-qualified comparison call.
- `make_equal` and `make_cmp_arms`: build pattern arms for recursive comparison chaining.
- `recursive_match(members)`: folds member comparisons into nested `match` expressions.
- `cmp_fn` and `cmp_impl`: emit the associated method and enclosing impl.

## Control Flow
`go` visits the target item. Structs and tuple structs collect `SelfOther` pairs and feed them into `recursive_match`, which compares fields lexicographically. The last field produces a raw comparison call; earlier fields wrap the later result in `match` arms that continue on `Equal` and short-circuit otherwise. Enums add discriminant-value locals, build per-variant arms with `EnumMatchBuilder`, and fall back to discriminant comparison when the variants differ. `cmp_fn` returns either `Ordering` or `Option<Ordering>` depending on mode. Unions are rejected.

## Dependencies
- `rust-derive-ord.h`, `rust-ast.h`, `rust-derive-cmp-common.h`, `rust-derive.h`, `rust-item.h`, `rust-system.h`.
- Uses `LangItem::OPTION_SOME` and standard core comparison paths.

## Integration Points
- `rust-derive.cc` instantiates this visitor twice conceptually: once for `BuiltinMacro::Ord` with `Ordering::Total`, once for `BuiltinMacro::PartialOrd` with `Ordering::Partial`.
- Shares `EnumMatchBuilder` and `SelfOther` helpers with `PartialEq`.

## Risks
- The recursive match builder depends on precise move ordering of `unique_ptr` members; subtle changes could easily break AST ownership.
- Partial ordering wraps `Ordering::Equal` in `Option::Some`, but other non-equal results are propagated directly from `PartialOrd::partial_cmp`; semantic mismatches here would be hard to spot without tests.
- Union support is rejected eagerly, so the caller must tolerate the no-item path.

## Test/Build Signals
- Emits a direct diagnostic for union derives.
- Comments provide expected generated code sketches for structs and enums, which are strong review/build signals.
- Later trait checking validates the added `Ord`/`PartialOrd` bounds on generics.
