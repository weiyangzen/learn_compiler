# Research: sources/bpf-next/drivers/acpi/acpica/dbtest.c

Source group: `group-001021-818ad422316b`
Grouped report: `Docs/researches/groups/group-001021-818ad422316b_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbtest.c`
- Purpose: active debugger test harness that exercises namespace data objects through interpreter-driven reads/writes and can batch-evaluate predefined names.
- Important symbols: `acpi_db_execute_test`, `acpi_db_test_all_objects`, per-type testers (`acpi_db_test_integer_type`, `..._buffer_type`, `..._string_type`, `..._package_type`, `..._field_unit_type`), and embedded AML bytecode for synthetic methods `\\_T98`/`\\_T99`.
- Dependencies/integration: installs temporary control methods with `acpi_install_method`, uses `acpi_evaluate_object` to force the AML interpreter to perform reads/writes, and walks the entire namespace for supported object types.
- Risks/study notes: this code mutates live ACPI objects and can touch system memory/I/O/PCI config fields; default arguments for predefined methods are synthetic and sometimes intentionally “garbage”; predefined-name evaluation also appears to leave allocated return buffers unfreed.
