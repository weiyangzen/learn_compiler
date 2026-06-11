# Research: sources/bpf-next/drivers/acpi/acpica/dsmethod.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dsmethod.c`
- Purpose: core control-method lifecycle management: auto-serialization scanning, exception processing, mutex creation, method entry, nested call setup, restart after callee return, and termination/cleanup.
- Important symbols: `acpi_ds_auto_serialize_method`, `acpi_ds_detect_named_opcodes`, `acpi_ds_method_error`, `acpi_ds_begin_method_execution`, `acpi_ds_call_control_method`, `acpi_ds_restart_control_method`, `acpi_ds_terminate_control_method`.
- Dependencies/integration: central bridge among parser, interpreter, namespace deletion, owner-id management, sync-level/mutex rules, implicit-return handling, and trace hooks. It is the main state machine around ACPICA method execution.
- Risks/study notes: concurrency handling is subtle: lazy mutex allocation, recursive acquisition depth, sync-level validation, and delayed permanent serialization via `ACPI_METHOD_SERIALIZED_PENDING`; termination deletes method-created namespace objects unless execution is module-level or still concurrent.
