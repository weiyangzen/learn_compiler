# Research: sources/bpf-next/lib/test_objagg.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_objagg.c`
Purpose: comprehensive test module for `linux/objagg.h`, covering non-delta aggregation, delta-based aggregation, stats accounting, and hint generation/consumption.

Important symbols/configuration: `struct world` tracks live roots/deltas and object references; `root_create/destroy` and `delta_create/destroy` are callback implementations for `objagg_ops`; `nodelta_ops` and `delta_ops` define the two behavior modes. The large `action_items[]` table is an executable scenario for expected root/delta counts and stats after each get/put.

Dependencies/integration: depends on objagg core, random bytes for root payload uniqueness, slab allocation, and module init/exit. `objagg_stats_get()` / `objagg_hints_get()` are central to verification.

Risks: stats-order checking is subtle; `check_expect_stats_neigh()` exists because ordering may vary among equal-count entries. The test assumes callback lifecycles and refcount behavior precisely match the documented aggregation model.

Study notes: start with `test_nodelta()` for the basic object lifecycle, then `test_delta()` for aggregation behavior, and finally `test_hints()` to see how a previously observed distribution is re-encoded into reusable placement hints.
