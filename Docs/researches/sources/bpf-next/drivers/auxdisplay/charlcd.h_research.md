# Research: sources/bpf-next/drivers/auxdisplay/charlcd.h

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/charlcd.h`
Purpose: public interface for character-LCD drivers. It defines state flags, small enums for on/off, shifts, font size, line count, `struct charlcd`, and the required/optional `struct charlcd_ops` callbacks.

Dependencies/integration: this header is the contract consumed by `charlcd.c` and backends like `hd44780.c`, `lcd2s.c`, and `panel.c`. Study notes: comments matter here because the core assumes cursor/address side effects around callbacks rather than querying hardware state.
