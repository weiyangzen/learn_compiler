# Research: sources/binutils-gdb/gdb/cli/cli-dump.c

Source group: `group-000288-e69d3eb4facf`
Grouped report: `Docs/researches/groups/group-000288-e69d3eb4facf_research.md`

## `sources/binutils-gdb/gdb/cli/cli-dump.c`
- Purpose: implements CLI commands for dumping memory/value data to files and restoring file contents back into target memory.
- Important symbols/config: `dump_memory_to_file`, `dump_value_to_file`, `restore_command`, `restore_binary_file`, `restore_one_section`, `scan_expression`, `scan_filename`, `bfd_openr_or_error`, `bfd_openw_or_error`, `dump_context`, and prefix command lists for `dump`, `append`, `srec`, `ihex`, `verilog`, `tekhex`, `binary`.
- Dependencies: CLI command registration/completion, expression evaluation, target memory read/write APIs, BFD object-format APIs, inferior architecture info, file helpers, and `gdb::byte_vector`.
- Integration role: bridges debugger memory/value access with persistent binary/object-file formats, including raw binary and BFD-backed formats such as S-record, Intel HEX, Verilog hex, and TekHex.
- Risks: filename parsing is simplistic and explicitly lacks robust quoted-string handling; large memory ranges are read into memory at once; BFD append mode is unsupported and hard-errors; restore writes warn on target write failure but may already have partially modified memory.
- Study notes: the command hierarchy is built by composing generic prefix commands with per-format handlers; “binary” restore semantics differ from sectioned object restore because offsets/ranges are treated as file-relative byte positions, not section VMAs.
