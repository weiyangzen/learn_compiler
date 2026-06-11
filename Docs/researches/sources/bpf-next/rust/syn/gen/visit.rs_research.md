# Research: sources/bpf-next/rust/syn/gen/visit.rs

Source group: `group-004174-9a9a1ed470ac`
Grouped report: `Docs/researches/groups/group-004174-9a9a1ed470ac_research.md`

## `sources/bpf-next/rust/syn/gen/visit.rs`
Generated shared-borrow visitor framework for the same AST surface. It defines the `Visit<'ast>` trait plus default `visit_*` walkers that recursively traverse syntax trees while mostly ignoring punctuation.

- Core API: `pub trait Visit<'ast>` exposes overridable hooks per node kind, each defaulting to the matching free `visit_*` function. This is the standard extensibility pattern: override a method, optionally call the free function to continue recursion.
- Important helper macros/config: `full!` dispatches full-AST-only logic and becomes `unreachable!()` under `derive` without `full`; `skip!` explicitly discards punctuation/token fields; `#![allow(unused_variables)]` and `#![allow(clippy::needless_pass_by_ref_mut)]` support generated traversal style.
- Dependencies are narrow but important: `crate::punctuated::Punctuated` is used to iterate list nodes; `proc_macro2::Ident`, `Span`, and `TokenStream` are the primary external syntax primitives; traversal is over `crate::*` AST node types only.
- Integration role: this is the read-only traversal layer for `syn`, letting downstream analyzers, linters, and proc-macro helpers inspect AST structure without mutating it. Token streams and spans are exposed through dedicated hooks rather than expanded recursively.
- Traversal semantics are intentionally structural: many delimiters/keywords are skipped, `visit_ident` delegates to `visit_span`, `visit_token_stream` and `visit_span` are no-op by default, and `Verbatim` nodes are treated opaquely via `visit_token_stream`.
- Risks/study notes: generated code must stay synchronized with AST variants and feature gating; under non-`full` builds, full-only variants rely on `full!(...)` being unreachable, so schema drift would surface as logic bugs; because punctuation and many raw tokens are skipped, consumers needing formatting-sensitive analysis must override lower-level hooks rather than relying on default recursion alone.
