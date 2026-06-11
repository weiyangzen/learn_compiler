# Research: sources/babeltrace/src/plugins/text/pretty/pretty.h

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/pretty/pretty.h`
Purpose: declares the pretty sink’s state, option model, and externally implemented printing hooks.

Important symbols/configuration: `ENUMERATION_MAX_BITFLAGS_COUNT` fixes reusable label-array capacity to 64 bits; `pretty_default` and `pretty_color_option` encode option policy; `pretty_options` expands all CLI-visible toggles; `pretty_component` stores iterator, output streams, formatting buffers, timestamp deltas, reusable enumeration-label arrays, and component identity/logging fields.

Dependencies: GLib, stdio, booleans, and Babeltrace2.

Integration role: shared structure definition for pretty component initialization and rendering code.

Risks: many booleans create a large configuration surface with interacting defaults; reusable `enum_bit_labels` improve performance but require careful reset discipline in the unseen printing code.

Study notes: this header explains the option explosion in `pretty.c`; the sink is heavily parameter-driven compared to `details`.
