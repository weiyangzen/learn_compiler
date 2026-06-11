# Research: sources/babeltrace/src/ctf-writer/clock-class.h

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/clock-class.h`
Purpose: declares the concrete `bt_ctf_clock_class` layout and its internal API.

Important symbols/configuration:
- Struct fields: `name`, `description`, `frequency`, `precision`, `offset_s`, `offset`, `uuid`, `uuid_set`, `absolute`, `frozen`.
- `frozen` comment documents lifecycle: properties become immutable after adding the clock to a stream class.

Dependencies/integration:
- Pulls in GLib, UUID types, shared object base, and public writer types.
- Serves as the private companion to the public writer clock API wrapped by [`clock.c`](#sourcesbabeltracesrcctf-writerclockc).

Risks:
- Header exposes full mutable layout internally, so internal code can bypass setter invariants.
- No explicit invariant comments for required `name`/validity beyond the helper API.

Study notes:
- Distinguish “clock class” from runtime “clock”: this file defines the metadata class, not the ticking instance.
