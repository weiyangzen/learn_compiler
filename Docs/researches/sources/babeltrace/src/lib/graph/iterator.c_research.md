# Research: sources/babeltrace/src/lib/graph/iterator.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/iterator.c`
Implements the core message-iterator state machine: creation on connected input ports, user init/finalize dispatch, `next`, seek capability queries, seek-beginning, seek-to-time, auto-seek fallback, connection tracking, and extensive dev-mode validation of clock monotonicity and per-stream message sequencing. It depends on component classes, graph state, connections, many message/trace-IR types, and the clock-correlation validator; integration-wise it is the execution boundary between user-defined source/filter iterator classes and downstream consumers. Risks/study notes: this file is state-heavy and cast-heavy, auto-seek temporarily swaps `iterator->methods.next` and can rewrite discarded-items messages/count availability, seeking is only legal from specific states, and finalization carefully detaches upstream/downstream iterators to avoid dangling weak links.
