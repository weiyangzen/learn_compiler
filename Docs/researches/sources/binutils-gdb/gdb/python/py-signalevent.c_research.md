# Research: sources/binutils-gdb/gdb/python/py-signalevent.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-signalevent.c`
- Purpose: constructs Python stop-event objects for signal stops.
- Important symbols: `create_signal_event_object` wraps `create_stop_event_object`, converts `gdb_signal` to a name string, and adds `stop_signal`.
- Dependencies: `py-stopevent.h`, event object creation helpers, `gdb_signal_to_name`.
- Integration role: specialized event constructor used by stop-event emission when the inferior stops for a signal other than trap/zero.
- Risks: small wrapper, but it assumes signal name conversion always succeeds.
- Study notes: event payload is additive: base thread/details info from `create_stop_event_object`, plus `stop_signal`.
