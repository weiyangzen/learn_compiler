# Research: sources/babeltrace/src/plugins/text/pretty/pretty.c

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/pretty/pretty.c`
Purpose: setup, parameter parsing, iterator hookup, and consume loop for the classic pretty-print sink.

Important symbols/configuration: supported MIP range is `0..1`; `pretty_component` lifecycle is handled by `create_pretty()`/`destroy_pretty_data()`; `handle_message()` only renders `EVENT`, `DISCARDED_EVENTS`, and `DISCARDED_PACKETS`; params include color, output path, timestamp controls, verbosity, field/name visibility switches, and enum-flag printing; `apply_params()` expands defaults like `name-default` and `field-default` into many specific booleans; `set_use_colors()` derives final color behavior from chosen mode and output destination.

Dependencies: Babeltrace2 sink/iterator APIs, GLib strings/ptr arrays, param-validation helpers, common utilities, and printing routines declared in `pretty.h` but implemented elsewhere.

Integration role: control plane for the `sink.text.pretty` component, which emits Babeltrace 1-style compact textual output.

Risks: output-file open error logging appears to reference `validate_error` instead of the path, which is likely misleading in failures; only a subset of message types is handled, so others are silently ignored by `handle_message()`; enum-label arrays are preallocated only when `print-enum-flags` is enabled, so downstream code must respect that option.

Study notes: this file is mostly about option normalization. The actual formatting logic is delegated to `pretty_print_*` helpers not shown here.
