# Research: sources/bpf-next/drivers/acpi/acpica/nswalk.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nswalk.c`
- Purpose: internal namespace tree walking utilities. Provides sibling iteration and a depth-first walker with optional descending/ascending callbacks.
- Important symbols: `acpi_ns_get_next_node()`, `acpi_ns_get_next_node_typed()`, `acpi_ns_walk_namespace()`. Flags of interest include `ACPI_NS_WALK_TEMP_NODES` and `ACPI_NS_WALK_UNLOCK`.
- Dependencies/integration: operates directly on namespace `child/peer/parent` links and cooperates with namespace mutex management via `acpi_ut_release_mutex/acquire_mutex` around callbacks. Higher-level public walking APIs wrap this function.
- Risks: callback reentrancy is intentionally supported by dropping the namespace mutex, so temporary nodes are skipped by default to avoid races with method-execution-created objects. Traversal state depends on `node_previously_visited`, so callback status codes (`AE_CTRL_DEPTH`, `AE_CTRL_TERMINATE`) materially affect tree coverage.
- Study notes: this is a modified depth-first traversal that can visit matching nodes on descent and ascent; the same primitive is reused for enumeration-style public APIs.
