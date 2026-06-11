# Research: sources/bpf-next/tools/perf/util/ordered-events.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/ordered-events.c`
- Purpose: maintains a timestamp-ordered event queue with bounded memory, optional event duplication, and several flushing strategies.
- Important symbols: `ordered_events__queue`, `ordered_events__flush`, `ordered_events__flush_time`, `ordered_events__delete`, `ordered_events__init/free/reinit`, internal `queue_event`, `alloc_event`, `do_flush`.
- Dependencies/integration: coupled to session replay/delivery (`deliver` callback), `session_done()`, progress UI, and perf event payload ownership rules.
- Risks/study notes: insertion is list-based and optimized around temporal locality, not worst-case scale; `copy_on_queue` changes ownership semantics; half-flush logic assumes non-empty queue and timestamp monotonicity is only advisory (`nr_unordered_events` tracks violations).
