# Research: sources/bpf-next/drivers/acpi/apei/Makefile

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/apei/Makefile`
Purpose: object selection and composition for the APEI subsystem.

Important symbols/configuration: `obj-$(CONFIG_ACPI_APEI)` adds `apei.o`; `apei-y` aggregates `apei-base.o hest.o erst.o bert.o`; feature objects include `ghes.o`, `ghes_helpers.o`, `einj.o` with `einj-y := einj-core.o` and optional `einj-cxl.o`, `erst-dbg.o`, and `ghes-nvidia.o`. There is a compiler/KASAN workaround disabling `KASAN_SANITIZE_ghes.o` for certain clang test builds.

Dependencies/integration: maps directly to Kconfig symbols and expresses which sources become part of composite objects.

Risks: the clang/KASAN conditional is narrowly targeted and easy to miss when diagnosing GHES behavior differences between configs. `einj.o` is a multi-object aggregate, unlike the single-object entries around it.

Study notes: this file is the quickest way to see feature-to-object linkage before reading the implementation files.
