# Research: sources/bpf-next/rust/syn/expr.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/expr.rs`
- Purpose: the core expression AST plus most of Syn’s expression parser and printer. It defines `Expr`, many `Expr*` structs, supporting enums like `Member`, `RangeLimits`, `PointerMutability`, and feature-gated parsing/printing submodules.
- Important symbols: `Expr` is `#[non_exhaustive]` and spans full Rust expression grammar plus `Verbatim`; `Expr::PLACEHOLDER` supports in-place tree rewrites; `Expr::parse_without_eager_brace`, `parse_with_earlier_boundary_rule`, and `peek` encode Rust grammar ambiguities.
- Dependencies/configuration: large dependency surface including attributes, patterns, types, paths, precedence, generics, blocks, macros, literals, operators, and `fixup::FixupContext`; many branches are gated on `full`, `derive`, `parsing`, and `printing`.
- Integration role: this is a central grammar engine. Parsers in other files rely on its special entry points for conditions, match arms, discriminants, field values, and verbatim fallbacks; printers use it to round-trip ASTs while preserving parseability.
- Risks: highly ambiguity-sensitive code paths use speculative parsing, eager-boundary rules, and explicit precedence/fixup logic; small changes can introduce round-trip regressions, incorrect brace binding, bad match-arm parsing, or invalid cast/field/call reconstruction. `Verbatim` is a lossy escape hatch for unsupported syntax.
- Study notes: `full` and non-`full` modes differ substantially. Non-`full` supports only a subset and deliberately emits `unsupported expression` or `Expr::Verbatim` in some cases. The printing half is as important as parsing: many helpers exist only to preserve reparsability, not just aesthetics.
