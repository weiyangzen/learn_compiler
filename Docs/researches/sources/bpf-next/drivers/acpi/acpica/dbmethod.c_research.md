# Research: sources/bpf-next/drivers/acpi/acpica/dbmethod.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbmethod.c`
- Purpose: AML debugger support for live method execution control: setting breakpoints, forcing single-step-to-call, mutating method args/locals or integer namespace nodes, optional disassembly, and batch evaluation of methods/objects.
- Important symbols: `acpi_db_set_method_breakpoint`, `acpi_db_set_method_call_breakpoint`, `acpi_db_set_method_data`, `acpi_db_evaluate_object`, `acpi_db_walk_for_execute`, `acpi_db_walk_for_execute_all`; `ACPI_DISASSEMBLER` gates disassembly helpers; globals like `acpi_gbl_step_to_next_call` and `acpi_gbl_method_executing` coordinate with the interpreter/debugger.
- Dependencies/integration: leans on namespace lookup, parse/walk state, method locals/args storage (`acpi_ds_store_object_to_local`), ACPICA predefined-name metadata, and `acpi_walk_namespace` for batch execution. `acpi_db_evaluate_object` is the common execution backend for `Evaluate/Execute/All`.
- Risks/study notes: several paths intentionally ignore evaluation failures after printing; `acpi_db_evaluate_object` and predefined walkers do not free `return_obj.pointer` after `ACPI_ALLOCATE_BUFFER`; `acpi_db_disassemble_method` has multiple early-return error paths after allocations/owner-id setup, so it is worth tracing cleanup behavior carefully.
