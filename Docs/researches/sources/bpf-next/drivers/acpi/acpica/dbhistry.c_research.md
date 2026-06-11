# Research: sources/bpf-next/drivers/acpi/acpica/dbhistry.c

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbhistry.c`
- Purpose: maintains debugger command history in a fixed-size circular buffer.
- Important symbols: `HISTORY_SIZE` (40), `HISTORY_INFO`, and the APIs `acpi_db_add_to_history`, `acpi_db_display_history`, `acpi_db_get_from_history`, `acpi_db_get_history_by_index`.
- Integration role: `dbinput.c` records parsed commands here and replays entries via `!` / `!!`.
- Risks: memory for each slot is manually reused/reallocated; there is no locking, so this assumes single-threaded command input. `acpi_db_get_history_by_index` prints `history_index` on failure instead of the requested `cmd_num`, which makes the error message misleading.
- Study notes: the circular-buffer bookkeeping is simple: `lo_history` tracks oldest valid slot, `next_history_index` the overwrite point, and `cmd_num` is a monotonically increasing external identifier.
