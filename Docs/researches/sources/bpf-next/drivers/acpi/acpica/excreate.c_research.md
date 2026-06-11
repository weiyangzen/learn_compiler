# Research: sources/bpf-next/drivers/acpi/acpica/excreate.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/excreate.c`
- Purpose: executor helpers that materialize namespace-backed AML objects such as aliases, events, mutexes, regions, processors, power resources, and methods.
- Important symbols: `acpi_ex_create_alias()` collapses alias chains so aliases always point one hop from the real target; `acpi_ex_create_event()` creates an unsignaled OS semaphore-backed event object; `acpi_ex_create_mutex()` creates an OS mutex and stores sync level/node metadata; `acpi_ex_create_region()` creates a region plus secondary-extra object holding AML pointers/scope for deferred region-argument evaluation; `acpi_ex_create_method()` stores AML start/length and decodes method flags into arg count, serialized flag, and sync level.
- Dependencies: namespace attach helpers, OS mutex/semaphore creation, AML flag constants, secondary-object support for regions.
- Integration role: construction layer used while loading/parsing AML namespace objects before later execution/evaluation.
- Risks: regions are created even with invalid space IDs, with failure deferred to runtime use; many objects rely on later runtime initialization or deferred argument evaluation; alias creation intentionally mutates the alias node type based on whether the target is a method.
- Study notes: region creation is especially important because it stores AML locations, not evaluated address/length, which later I/O code depends on.
