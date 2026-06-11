# Research: sources/babeltrace/src/lib/trace-ir/clock-class.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/trace-ir/clock-class.c`
Purpose: implements trace IR clock-class creation, metadata mutation, origin semantics, user attributes, clock snapshot pool setup, and cycles-to-nanoseconds conversion. Important symbols are `bt_clock_class_create()`, the many getters/setters for namespace/name/uid/frequency/precision/accuracy/origin/UUID, `_bt_clock_class_freeze()`, `bt_clock_class_cycles_to_ns_from_origin()`, and `bt_clock_class_has_same_identity()`. Dependencies: graph/component linkage for MIP version capture, clock snapshot pool/object pool, value user attributes, UUID/utils helpers, and property availability fields; integration role is central trace timing metadata used by event/packet/stream messages and clock snapshots. Risks/study notes: many APIs are MIP-version-gated (`UUID`/legacy vs `namespace+uid`/new identity), `frequency` and `offset_cycles` invariants are strict, and origin/custom-origin memory must stay consistent across setters; study alongside `clock-snapshot` and MIP negotiation to understand version-dependent behavior.
