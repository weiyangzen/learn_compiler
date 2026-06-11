# Research: sources/bpf-next/drivers/acpi/acpica/exoparg3.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exoparg3.c`
- Purpose: handles 3-argument AML opcodes here limited to `Fatal`, `External`, and `Mid`.
- Important symbols/config: `AML_FATAL_OP` packages arguments into `struct acpi_signal_fatal_info` and conditionally returns `AE_ERROR` unless `ACPI_CONTINUE_ON_FATAL` is defined; `AML_MID_OP` preserves source object kind by allocating the result with `operand[0]->common.type`.
- Dependencies/integration: ties AML fatal signaling to the OS layer with `acpi_os_signal`, and uses `acpi_ex_store` plus manual buffer allocation/copy for substring/subbuffer extraction.
- Risks/study notes: `Mid` shares string/buffer layout fields and then writes through `return_desc->string.*`, so understanding ACPICA’s common object layout matters. `External` is intentionally ignored with logging because it should be dead code in valid AML streams.
