# Research: sources/bpf-next/drivers/acpi/acpica/utinit.c

Source group: `group-001028-114aa2b6af00`
Grouped report: `Docs/researches/groups/group-001028-114aa2b6af00_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utinit.c`
Purpose: initialize and tear down ACPICA global runtime state. Key symbols: `acpi_ut_init_globals`, static `acpi_ut_free_gpe_lists`, static `acpi_ut_terminate`, `acpi_ut_subsystem_shutdown`. Dependencies: cache creation/deletion, namespace/table/event/interface termination, many global structures and counters, reduced-hardware gating. Integration role: subsystem bootstrap/reset/shutdown spine, including warm-restart-safe global reinitialization. Risks/study notes: shutdown ordering matters (`ev` -> interfaces -> namespace -> tables -> globals -> caches); root-node struct is manually initialized in place; GPE lists and address-range lists are explicitly drained to avoid stale global state.
