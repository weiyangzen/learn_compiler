# Research: sources/bpf-next/lib/test_static_key_base.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_static_key_base.c`
Purpose: support module exporting baseline static keys for cross-module static-key testing.

Important symbols/configuration: exports old-style `struct static_key` instances and new-style `DEFINE_STATIC_KEY_{TRUE,FALSE}` instances; `test_static_key_base_init()` inverts the “inv” variants so consumers can validate both default and toggled states.

Dependencies/integration: depends on jump-label/static-key infrastructure and symbol export; meant to be loaded alongside `test_static_keys.c`.

Risks: no self-verification here; correctness is observed indirectly by external consumers. It mutates key state at init, so load order matters for tests expecting inverted baselines.

Study notes: this is fixture/setup code, not a full test. The important distinction is old API vs new typed wrappers (`static_key_true/false`).
