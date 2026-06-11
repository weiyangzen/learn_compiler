# Research: sources/binutils-gdb/gdb/python/py-connection.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-connection.c`
- Implements `gdb.TargetConnection` and subtype `gdb.RemoteTargetConnection`, wrapping `process_stratum_target*`.
- Important symbols: `connection_object`, cache `all_connection_objects`, `target_to_connection_object`, `gdbpy_connections`, observer callback `connpy_connection_removed`, and remote-only `send_packet`.
- Dependencies: inferior/target stack, remote protocol support, connection-removed observer, event framework, target switching helpers.
- Integration role: exposes active target connections to Python, preserves one wrapper per target, emits `connection_removed`, and gives remote connections a low-level packet escape hatch.
- Risks/study notes: object validity is pointer-based and flips to invalid on target removal. `send_packet` only accepts non-empty bytes/ASCII strings and temporarily switches current target context, so misuse is potentially disruptive.
