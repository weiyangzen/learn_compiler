# Chunk Research: chunk_14b35f6c40df_0002

Source path: `sources/rust/src/tools/rust-analyzer/crates/ide-db/src/generated/lints.rs`
Line range: 9201-19165

## Scope

This chunk is a middle slice of a generated Rust source file produced by `cargo xtask codegen lint-definitions`. The visible file-level API is a static lint metadata table for rust-analyzer. The chunk does not define new Rust functions, modules, traits, impl blocks, or executable logic; it contributes entries to existing public constants declared outside or at the transition inside this range.

The range starts inside the tail of the `FEATURES` array entry for `hint_must_use`, then contains feature entries from `hint_prefetch` through `yield_expr`. It closes `FEATURES` at line 17355, opens `pub const CLIPPY_LINTS: &[Lint]` at line 17357, and then contains Clippy lint entries from `clippy::absolute_paths` through the start of `clippy::integer_division_remainder_used`. The chunk ends before the final fields of `clippy::integer_division_remainder_used`.

Within the requested lines, 657 `label` fields are visible: 431 non-Clippy feature labels and 226 `clippy::` labels. There are also raw-string documentation examples embedded in descriptions; these include Rust-looking declarations such as `pub const THIS_IS_OKAY`, but they are documentation text, not compiled APIs in this file.

## APIs And Data Defined

The chunk contributes data to these generated public APIs:

- `FEATURES: &[Lint]`: started before this chunk at line 2156 and closed in this chunk at line 17355. Entries describe unstable Rust language, library, target, compiler-internal, and experimental features. Each entry uses the shared `Lint` shape: `label`, `description`, `default_severity`, `warn_since`, and `deny_since`.
- `CLIPPY_LINTS: &[Lint]`: opened in this chunk at line 17357. Entries describe Clippy lint names and short documentation strings. This chunk contains the beginning of the table through `clippy::integer_division_remainder_used`.
- The visible entries use `Severity::Allow` throughout the labels counted in this chunk. The `warn_since` and `deny_since` fields visible here are `None`; no edition-gated severity transition is visible inside the requested range.

Feature metadata in this slice is organized alphabetically from `hint_prefetch` to `yield_expr`. It covers topics including unstable target features, iterator APIs, macro features, generic const features, coroutine/generator features, async and pinning features, allocator and collection internals, pattern and type-system experiments, strict provenance APIs, transparent unions, trait upcasting, unsized locals, and compiler-internal features. Many descriptions include tracking issue links; 48 visible feature descriptions state that the feature has no tracking issue and is likely compiler-internal.

Clippy metadata in this slice is also alphabetical at the table level. It begins at `clippy::absolute_paths` and covers the `a` through early `i` prefix range, including categories around absolute paths, assertions, casts, clone/copy behavior, collection usage, formatting, future/send checks, floating point comparisons, hashing/borrow semantics, implicit returns or saturating arithmetic, indexing/slicing, open options, infinite iteration or loops, inline attributes, and integer division.

## Control Flow

There is no local runtime control flow. The chunk is a sequence of `Lint` struct literals inside static slice expressions.

Control flow involving this data happens in consumers outside the generated file:

- Feature completions iterate over `FEATURES`, skip already present feature names, and create completion items with the entry description as documentation.
- Lint completions chain Clippy groups, default rustc lints, `CLIPPY_LINTS`, and rustdoc lints, split labels on `::`, filter by qualified or unqualified context, and create completion items.
- Hover rendering selects `FEATURES`, `DEFAULT_LINTS`, or `CLIPPY_LINTS` based on the attribute path and whether the hovered token is qualified as `clippy::`.
- Diagnostics build maps from generated lint slices and lint groups, then use those maps to determine default severity and lint-group membership for rustc and Clippy diagnostics.

The order of entries mainly affects completion presentation and deterministic generated output. Lookup consumers build hash maps or scan slices by label.

## State And Data Effects

The chunk has no mutable state and performs no I/O. It defines compile-time immutable metadata embedded in the rust-analyzer binary.

The state affected indirectly is editor-facing analysis state:

- Completion items for `#![feature(...)]` and lint attributes depend on labels and descriptions in this table.
- Hover text for feature and lint attributes depends on matching the token text to these labels.
- Diagnostic severity handling depends on `default_severity`, `warn_since`, and `deny_since` values when rust-analyzer reconciles rustc or Clippy diagnostics with local lint attributes.
- Clippy diagnostics are keyed after stripping the `clippy::` prefix in `ide-diagnostics`, so labels in this table must keep that prefix for generated map construction.

Because this file is generated data, the most important state invariant is consistency with upstream rustc and Clippy lint definitions at the time codegen was run.

## Dependencies

Direct type dependencies are declared at the top of the file outside this chunk:

- `span::Edition` supplies the edition type used by `warn_since` and `deny_since`.
- `crate::Severity` supplies severity values such as `Severity::Allow`.
- `Lint` and `LintGroup` are the generated structs that shape the data.

Important rust-analyzer consumers visible elsewhere in the repository include:

- `sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/feature.rs`, which imports `FEATURES` and `Lint` for feature-name completions.
- `sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/lint.rs`, which imports `CLIPPY_LINTS`, `CLIPPY_LINT_GROUPS`, `DEFAULT_LINTS`, `RUSTDOC_LINTS`, and `Lint` for lint-attribute completions.
- `sources/rust/src/tools/rust-analyzer/crates/ide/src/hover/render.rs`, which imports `FEATURES`, `DEFAULT_LINTS`, and `CLIPPY_LINTS` to render hover documentation for feature and lint attributes.
- `sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/lib.rs`, which builds rustc and Clippy lint maps from generated lint arrays and groups. Its Clippy map strips the `clippy::` prefix, so labels must remain prefixed in this generated table.
- `sources/rust/src/tools/rust-analyzer/crates/ide-db/src/helpers.rs`, whose `lint_eq_or_in_group` helper searches generated lint-group arrays. The Clippy entries in this chunk may be referenced by group children declared later in `CLIPPY_LINT_GROUPS`, outside this chunk.

## Risks And Invariants

- Boundary completeness is a risk for chunk-local analysis: line 9201 is inside the previous `hint_must_use` entry, and line 19165 is inside the description for `clippy::integer_division_remainder_used`.
- Labels are API-like data. Renaming, removing, prefix-stripping, or changing case can break completions, hovers, diagnostic lookup, or lint-group membership.
- `description` raw strings are user-facing documentation. Incorrect raw-string delimiters, accidental escaping changes, or malformed embedded Markdown can degrade hover and completion documentation even though the Rust syntax still compiles.
- All visible severities are effectively allow-by-default. Accidentally changing a default severity or adding edition transition fields would affect rust-analyzer diagnostic severity calculations.
- Generated ordering and content should not be manually edited. The header explicitly says the file is generated by `cargo xtask codegen lint-definitions`; manual changes risk divergence from upstream compiler and Clippy metadata.
- Labels in `CLIPPY_LINTS` include the `clippy::` namespace, while `ide-diagnostics` later strips that prefix for diagnostic-code lookup. This implicit contract is called out by a FIXME in the completion code and is easy to break if the table format changes.
- Documentation examples inside raw strings may contain code that looks like real declarations. Tools that parse this generated file with simple text matching can misclassify documentation text as actual Rust items.

## Unresolved Cross-Chunk References

- The `Lint` and `LintGroup` struct definitions, imports, and the `FEATURES` declaration are before this chunk. This chunk cannot stand alone syntactically without those earlier lines.
- The `hint_must_use` label and description begin before line 9201; this chunk only includes its closing severity fields and closing brace.
- The full `FEATURES` table begins at line 2156 and includes many entries before `hint_prefetch`; only its latter portion is visible here.
- `CLIPPY_LINTS` continues after line 19165 with the remaining fields of `clippy::integer_division_remainder_used` and many later Clippy lint entries. The table is not closed in this chunk.
- `CLIPPY_LINT_GROUPS` starts later at line 23402. Group membership for Clippy labels visible in this chunk, including whether they appear in groups such as `clippy::all`, `clippy::pedantic`, or `clippy::restriction`, must be resolved from later chunks.
- Default rustc lint tables, rustdoc lint tables, and lint-group tables outside this range are part of the same generated API surface and are consumed together with the entries researched here.
