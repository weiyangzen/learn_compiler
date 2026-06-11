# Research: sources/bpf-next/drivers/acpi/acpica/nssearch.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nssearch.c`
- Purpose: namespace name lookup and optional insertion. It implements single-scope search, parent-scope search per ACPI rules, and search-or-create behavior for namespace loading.
- Important symbols: `acpi_ns_search_one_scope()`, `acpi_ns_search_parent_tree()`, `acpi_ns_search_and_enter()`. Flags drive behavior: `ACPI_NS_OVERRIDE_IF_FOUND`, `ACPI_NS_ERROR_IF_FOUND`, `ACPI_NS_SEARCH_PARENT`, `ACPI_NS_TEMPORARY`.
- Dependencies/integration: uses namespace node child/peer lists directly, `acpi_ns_local()` to decide whether upward search is legal, `acpi_ut_repair_name()` for invalid names, and node lifecycle helpers (`acpi_ns_create_node`, `acpi_ns_install_node`, `acpi_ns_delete_children`, `acpi_ns_remove_node`). This is core infrastructure for both table load passes and execute-time lookup.
- Risks: search is explicitly linear over siblings; acceptable by design, but correctness depends on child/peer links staying consistent. Override mode can either detach object state or remove the node entirely depending on `acpi_gbl_runtime_namespace_override`, so caller expectations about node identity matter.
- Study notes: the file separates “where to search” from “whether to create”, and treats execute mode as lookup-only. Type checking is deferred after existence checks in parent search.
