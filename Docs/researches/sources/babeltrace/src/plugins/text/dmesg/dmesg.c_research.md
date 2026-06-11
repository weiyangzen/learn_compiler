# Research: sources/babeltrace/src/plugins/text/dmesg/dmesg.c

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/dmesg/dmesg.c`
Purpose: implements a source component that parses Linux `dmesg` text lines into Babeltrace messages.

Important symbols/configuration: supported MIP range is `0..1`; params are `no-extract-timestamp` and `path`; `dmesg_component` owns lazily created trace metadata and one stream/event class; `create_event_payload_fc()` builds a payload struct with a single `str` string member; `create_init_event_msg_from_line()` parses either `[sec.usec]` or `[YYYY-MM-DD HH:MM:sec.msec]` prefixes and lazily creates metadata once timestamp presence is known; iterator state machine emits stream beginning, event(s), then stream end.

Dependencies: Babeltrace2 source/message APIs, GLib strings, `bt_getline`, UTC conversion helper `bt_timegm`, parameter validation, libc I/O/string/ctype.

Integration role: converts plain text kernel log streams into a simple trace with one stream and one `"string"` event class, making them consumable by downstream Babeltrace sinks like `pretty` or `details`.

Risks: `dmesg_msg_iter_seek_beginning()` resets state variables but does not visibly `fseek()`/rewind the file handle here, so actual reseek behavior depends on framework behavior outside this snippet; empty/whitespace-only lines are skipped, which may drop significant blank separators; timestamp detection is heuristic and format-limited; `last_clock_value` is updated but unused in this file.

Study notes: the lazy metadata creation tied to first parsed line is the main design choice. It lets the component decide whether a clock class is needed without pre-scanning input.
