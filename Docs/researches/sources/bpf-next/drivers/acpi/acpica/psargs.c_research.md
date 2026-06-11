# Research: sources/bpf-next/drivers/acpi/acpica/psargs.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/psargs.c`
- Purpose: AML parser argument decoder. It consumes raw AML bytes into parse objects, package lengths, namepaths, field descriptors, and variable argument lists.
- Important symbols: package/name helpers `acpi_ps_get_next_package_length()`, `acpi_ps_get_next_package_end()`, `acpi_ps_get_next_namestring()`, `acpi_ps_get_next_namepath()`, `acpi_ps_get_next_simple_arg()`, field parsing via `acpi_ps_get_next_field()` and `acpi_ps_free_field_list()`, top-level `acpi_ps_get_next_arg()`.
- Dependencies/integration: tightly coupled to parser state (`struct acpi_parse_state`, `struct acpi_walk_state`), namespace lookup (`acpi_ns_lookup`) for method-call detection, and parse object allocation/append helpers. AML grammar constants (`ARGP_*`, field opcodes, name prefixes) drive all control flow.
- Risks: many paths rely on raw pointer arithmetic against `parser_state->aml/pkg_end`; malformed AML can quickly shift parser position into recovery paths. Method-call detection rewinds AML for `SuperName`/`Target` cases, so parser-state correctness is subtle. Connection-field parsing special-cases embedded `Buffer` forms and manually decodes their literal lengths.
- Study notes: this file is central to ACPICA’s hand-written parser. The key idea is that names are not just syntax; they are looked up during parse to decide whether subsequent bytes belong to a method call.
