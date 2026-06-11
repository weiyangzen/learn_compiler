# Research: sources/bpf-next/drivers/acpi/acpica/acnamesp.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acnamesp.h`
- Purpose: namespace subsystem API for loading, walking, lookup, object attachment, predefined-name validation/repair, dumping, and pathname conversion.
- Important symbols/config: lookup/walk flags (`ACPI_NS_*`), package-element sentinels, and broad `acpi_ns_*` prototype surface covering load, parse, lookup, conversion, evaluation, repair, and teardown.
- Dependencies: namespace nodes, walk state, operand objects, predefined info structs, evaluate info, callback types.
- Integration role: mediates between parsed AML names and runtime objects, including both initial namespace creation and later dynamic evaluation/repair.
- Risks: namespace lookup flags materially change semantics; object-repair routines can mask firmware defects by converting return values, which is good for compatibility but complicates reasoning.
- Study notes: follow the subsystem comments: init/load, walk/access, eval, predefined validation, repair, search, utils.
