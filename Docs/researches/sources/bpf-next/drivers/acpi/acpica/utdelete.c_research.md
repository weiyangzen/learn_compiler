# Research: sources/bpf-next/drivers/acpi/acpica/utdelete.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utdelete.c`
Purpose: object destruction and recursive reference-count maintenance for internal ACPICA objects. Key symbols: `acpi_ut_delete_internal_obj`, `acpi_ut_update_ref_count`, `acpi_ut_update_object_reference`, `acpi_ut_add_reference`, `acpi_ut_remove_reference`, `acpi_ut_delete_internal_object_list`. Dependencies: event/namespace/interpreter helpers, reference-count spinlock, address-range removal, GPE block deletion, mutex/semaphore teardown, secondary-object accessors. Integration role: core lifetime management for almost every runtime object type. Risks/study notes: deletion behavior is highly type-specific and includes unlinking region handlers, default-handler teardown callbacks, and special global-lock handling; reference updates walk package graphs iteratively with an explicit state stack to avoid recursion.
