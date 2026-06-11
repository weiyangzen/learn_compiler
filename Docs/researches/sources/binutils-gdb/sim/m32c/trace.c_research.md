# Research: sources/binutils-gdb/sim/m32c/trace.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/trace.c`
Tracing/disassembly support for the M32C minisim. It wraps BFD/disassembler APIs to read target memory, filters and sorts symbols, optionally loads source files for line correlation, and `sim_disasm_one` prints source context, symbol context, raw bytes, and decoded instruction text for the current PC. Integration depends on `current_bfd` being set by `sim_disasm_init` and on minisim memory/register APIs. Risks: heavy static state means one-program-at-a-time assumptions, and source lookup strips path prefixes heuristically, which can mismatch duplicate filenames.
