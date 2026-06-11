# Research: sources/bpf-next/drivers/acpi/acpica/tbxface.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/tbxface.c`
Purpose: public table-management interfaces for initialization, reallocation, lookup, reference release, and table-event handler registration. Key symbols: exported `acpi_initialize_tables`, `acpi_reallocate_root_table`, `acpi_get_table_header`, `acpi_get_table`, `acpi_put_table`, `acpi_get_table_by_index`, `acpi_install_table_handler`, `acpi_remove_table_handler`. Dependencies: root-table globals, `acpi_tb_parse_root_table`, `acpi_tb_get_table`/`put_table`, event/table mutexes, OS root-pointer lookup. Integration role: external API boundary between ACPICA internals and host OS/consumers. Risks/study notes: early-boot and late-boot table validation semantics differ; `acpi_reallocate_root_table` performs deferred verification when validation was disabled; several APIs deliberately set output pointers to `NULL` before work for OSPM compatibility.
