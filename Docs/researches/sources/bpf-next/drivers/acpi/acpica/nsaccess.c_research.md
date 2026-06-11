# Research: sources/bpf-next/drivers/acpi/acpica/nsaccess.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsaccess.c`
- Purpose: root namespace bootstrap and the core pathname lookup/create routine.
- Important symbols: `acpi_ns_root_initialize`, `acpi_ns_lookup`; globals touched include `acpi_gbl_root_node`, `acpi_gbl_fadt_gpe_device`, `acpi_gbl_ns_lookup_count`.
- Important configuration: `_OSI` predefined node creation depends on `acpi_gbl_create_osi_method`; ASL compiler and exec-app builds enable special branches.
- Dependencies: namespace mutex, predefined-name table `acpi_gbl_pre_defined_names`, node creation/attachment helpers, search-and-enter engine `acpi_ns_search_and_enter`, scope stack push.
- Integration role: foundational namespace population and resolution service used by table loading, AML execution, and object evaluation.
- Risks: relies on caller holding namespace lock for `acpi_ns_lookup`; path parsing handles AML internal format directly, so segment/prefix bugs would be central; type mismatches usually warn rather than fail.
- Study notes: root init creates static core objects like `_GPE`, `_REV`, `_OS_`, `_GL_`, `_OSI`; lookup carefully distinguishes root prefix, parent prefixes, dual/multi-name prefixes, alias dereference, and optional upward search rules.
