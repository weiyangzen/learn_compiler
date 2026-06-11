# Research: sources/bpf-next/rust/syn/punctuated.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/punctuated.rs`
- Implements `Punctuated<T, P>`, Syn’s core representation for separator-delimited sequences, backed by `inner: Vec<(T, P)>` plus `last: Option<Box<T>>`.
- Exposes sequence operations (`push_value`, `push_punct`, `push`, `insert`, `pop`, `pop_punct`, `trailing_punct`, indexing, iteration) and parser helpers `parse_terminated*` and `parse_separated_nonempty*`.
- Iterator surface is extensive: `Pairs`, `PairsMut`, `IntoPairs`, `IntoIter`, `Iter`, `IterMut`, plus `Pair<T, P>`. The borrowed iterators use trait objects wrapped in `NoDrop`/`TrivialDrop` to erase iterator concrete types without destructor overhead.
- Printing simply serializes `pairs()`. `fold` support exists behind `fold` and `full|derive` features.
- Risks/study notes: structural invariants matter a lot; several mutation APIs panic if punctuation/value ordering is violated. `parse_terminated` consumes to end-of-stream, while `parse_separated_nonempty` stops once the separator is absent, even if more tokens remain.
