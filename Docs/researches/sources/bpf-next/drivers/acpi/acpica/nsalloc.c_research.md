# Research: sources/bpf-next/drivers/acpi/acpica/nsalloc.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsalloc.c`
- Purpose: namespace node allocation, installation, unlinking, and subtree/owner-based deletion.
- Important symbols: `acpi_ns_create_node`, `acpi_ns_delete_node`, `acpi_ns_remove_node`, `acpi_ns_install_node`, `acpi_ns_delete_children`, `acpi_ns_delete_namespace_subtree`, `acpi_ns_delete_namespace_by_owner`.
- Dependencies: object cache `acpi_gbl_namespace_cache`, namespace mutex, object detach/remove-reference helpers, owner IDs from walk state.
- Integration role: lifecycle management for namespace nodes during table load, dynamic method-created nodes, and unload/cleanup paths.
- Risks: deletion helpers assume tree/link invariants hold; `acpi_ns_remove_node` linearly searches sibling list; subtree/owner deletion depends on careful detach-before-delete ordering.
- Study notes: owner IDs let ACPICA tear down all objects originating from one table or method; method-created non-local nodes mark the executing method as namespace-modifying for cleanup tracking.
