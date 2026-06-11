# Research: sources/bpf-next/drivers/acpi/acpica/exprep.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exprep.c`
- Purpose: prepares field operand objects before runtime use, including access width/byte alignment decoding and type-specific field initialization.
- Important symbols/config: `acpi_ex_decode_field_access` maps AML field flags to bit width and byte alignment, with special handling for `AML_FIELD_ACCESS_ANY` and buffer fields; `acpi_ex_prep_common_field_object` computes `access_byte_width`, `base_byte_offset`, and `start_field_bit_offset`.
- Dependencies/integration: this is the construction path behind region/bank/index/buffer fields and consumes namespace-attached objects, parse-object AML locations, and deferred argument evaluation (`acpi_ns_get_attached_object`, `acpi_ds_get_buffer_arguments`, `acpi_ns_attach_object`).
- Risks/study notes: access semantics differ sharply by field kind; EC fields may widen access for multi-byte reads, bank/index fields take extra references, and bank fields stash AML metadata in `common.next_object->extra`. The `ACPI_UNDER_DEVELOPMENT` access-generation code is currently dormant.
