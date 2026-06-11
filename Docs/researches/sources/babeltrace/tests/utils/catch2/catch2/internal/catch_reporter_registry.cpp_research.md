# Research: sources/babeltrace/tests/utils/catch2/catch2/internal/catch_reporter_registry.cpp

Source group: `group-000044-3832d9af67ed`
Grouped report: `Docs/researches/groups/group-000044-3832d9af67ed_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/internal/catch_reporter_registry.cpp`
Purpose: owns built-in reporter factory registration, listener registration, and reporter creation by name. Important symbols are `ReporterRegistryImpl`, constructor-time insertion of default reporters (`Automake`, `compact`, `console`, `JUnit`, `SonarQube`, `TAP`, `TeamCity`, `XML`, `JSON`), and `registerReporter`/`registerListener`; dependencies include reporter interfaces/factories, enforcement, move macros, case-insensitive comparisons, and reporter implementation headers. Integration role is reporter discovery/instantiation backbone, with risks around duplicate names and reserved `::` in reporter names.
