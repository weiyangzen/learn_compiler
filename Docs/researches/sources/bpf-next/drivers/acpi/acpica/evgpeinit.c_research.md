# Research: sources/bpf-next/drivers/acpi/acpica/evgpeinit.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evgpeinit.c`
- Purpose: initialize system GPE blocks from FADT data and update GPE method registrations when new tables are loaded.
- Important symbols: `ACPI_FADT_GPE_BLOCK_ADDRESS`, `acpi_ev_gpe_initialize`, `acpi_ev_update_gpes`, `acpi_ev_match_gpe_method`.
- Configuration: `ACPI_GPE_USE_LOGICAL_ADDRESSES` changes how FADT GPE addresses are interpreted; whole file is excluded by `!ACPI_REDUCED_HARDWARE`.
- Dependencies: namespace mutex/events mutex, FADT globals, GPE block creation, namespace walking, and ASCII hex parsing for `_Lxx/_Exx` method names.
- Integration role: boot-time code builds FADT GPE0/GPE1 blocks and later table-load code rescans namespaces owned by a new table to bind newly loaded `_Lxx/_Exx` methods to existing GPE descriptors.
- Risks: GPE0/GPE1 overlap is detected and GPE1 is ignored if overlapping. Method-name decoding is permissive: non-matching names are silently ignored, and duplicate method/type conflicts only log errors. `_Lxx/_Exx` handlers are skipped if a runtime/raw handler is already installed.
- Study notes: `acpi_ev_match_gpe_method` is the key bridge from namespace naming convention to runtime GPE dispatch flags.
