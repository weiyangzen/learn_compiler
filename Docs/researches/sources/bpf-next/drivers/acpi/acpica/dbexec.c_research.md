# Research: sources/bpf-next/drivers/acpi/acpica/dbexec.c

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbexec.c`
- Purpose: executes methods/objects from the debugger, including foreground evaluation, background execution, and multi-threaded stress execution.
- Important symbols: `acpi_db_execute`, `acpi_db_execute_method`, `acpi_db_execute_setup`, `acpi_db_create_execution_thread`, `acpi_db_create_execution_threads`, `acpi_db_delete_objects`.
- Dependencies/integration: relies on command-token conversion (`acpi_db_convert_to_object`), namespace handle lookup, `acpi_evaluate_object`, debugger output routing, and OS semaphore/thread primitives.
- Risks: method execution state is global (`acpi_gbl_db_method_info`, `acpi_gbl_method_executing`, `acpi_gbl_cm_single_step`), so concurrency is carefully serialized in some places but still debugger-global. Background/threaded runs also funnel return buffers through the fixed debugger buffer in `acpi_db_execute_method`, making this code unsuitable as a general concurrent evaluation pattern.
- Study notes: `acpi_db_execute_setup` shows how debugger names are normalized against the current scope. The threaded path is mainly a test harness; it auto-injects integer arguments representing thread count, thread ID, and thread index.
