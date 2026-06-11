# Research: sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-7.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/compact-eh-7.s`
Negative-ish compact EH state test using `.cfi_def_cfa_offset -32` and later restoring to `0`. It probes whether unusual CFA offsets are accepted in `.eh_frame_entry` mode.
