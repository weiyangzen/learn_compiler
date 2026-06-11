# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/debuglink.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/debuglink.s`
Purpose: crafted object containing fake `.gnu_debuglink`, `.gnu_debugaltlink`, local `.debug_str`, and a `.debug_info` CU referencing separate debug info. It tests separate-debug-file machinery and duplicated section dumping.

Important symbols/configuration: `.gnu_debuglink` filename plus CRC word, `.gnu_debugaltlink` filename plus 20-byte build-id-like payload, local strings `string1`/`string_end`, and DWARF CU using abbrevs from an external file. The assembly uses hard-coded offsets to avoid complex expressions.

Integration role: validates readelf/objdump handling of GNU debug link sections and mixed local/separate DWARF resources. It also checks tools can dump similarly named sections from both main and separate debug files.

Risks/study notes: DWARF here is intentionally minimal and partially synthetic; interpretation must stay within the visible layout rather than assuming a full valid separate file exists.
