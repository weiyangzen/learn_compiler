# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/memory.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/memory.py`
- Purpose: implements DAP `readMemory` and `writeMemory`.
- Important symbols/config: `read_memory` base64-encodes `gdb.selected_inferior().read_memory`; `write_memory` base64-decodes and writes directly to inferior memory.
- Dependencies/integration/risks: uses `.server.request/capability` and `.startup.DAPException`; error handling is asymmetric (`readMemory` wraps `MemoryError`, `writeMemory` does not), and no partial-read metadata is returned.
