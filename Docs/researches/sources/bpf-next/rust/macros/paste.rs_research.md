# Research: sources/bpf-next/rust/macros/paste.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/paste.rs`
Recursive token rewriter for `[< ... >]` paste syntax, supporting identifier/literal concatenation and modifiers `span`, `lower`, `upper`, plus cleanup of invisible delimiter groups in paths. It integrates as a more capable identifier pasting primitive than `concat_idents!`; main risk is that malformed input causes panics, and the visible implementation parses a `:span` modifier but still constructs the final `Ident` from the bracket group span, so that modifier appears ineffective here.
