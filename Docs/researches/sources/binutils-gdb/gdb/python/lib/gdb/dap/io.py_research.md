# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/io.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/io.py`
- Purpose: low-level JSON-RPC framing for DAP input/output streams.
- Important symbols/config: `read_json` parses `Content-Length` headers and returns decoded JSON or `None` on EOF/error; `start_json_writer` spawns a thread that assigns monotonically increasing `seq` numbers to outbound objects.
- Dependencies/integration/risks: depends on `.startup.start_thread` and logging helpers; header parsing ignores unknown headers, assumes a valid `Content-Length` appears before the blank line, and treats `OSError` as EOF.
