# Research: sources/babeltrace/src/plugins/text/plugin.c

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/plugin.c`
Purpose: registers the `text` plugin and its three component classes: `pretty` sink, `dmesg` source, and `details` sink.

Important symbols/configuration: plugin metadata (`description`, `author`, `license`, `version`); each component class declares description/help text plus init/finalize and MIP/iterator hooks as needed.

Dependencies: Babeltrace2 plugin macros and component headers from `pretty`, `dmesg`, and `details`.

Integration role: plugin manifest for plain-text input/output functionality.

Risks: macro registration hides control flow; runtime availability depends on linked implementations matching these declared hooks.

Study notes: this file is the quickest way to see the public plugin topology.
