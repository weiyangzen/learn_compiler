# Research: sources/bpf-next/include/net/codel.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/codel.h`
Purpose: public type/time definitions for the CoDel AQM implementation. Important symbols: `codel_time_t`, wrap-safe time macros, `struct codel_params`, `struct codel_vars`, `struct codel_stats`, and callback typedefs for queue integrations. Dependencies/integration: used by qdiscs and queue implementations that plug their enqueue timestamps, dequeue logic, drop logic, and backlog accounting into generic CoDel. Risks/study notes: CoDel time is a shifted 32-bit nanosecond clock with wrap-around semantics, so callers must use the supplied comparison macros; `ce_threshold` and DSCP-selector fields support ECN marking policies that are subtle to configure correctly.
