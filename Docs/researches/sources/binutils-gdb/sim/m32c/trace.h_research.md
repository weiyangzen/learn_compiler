# Research: sources/binutils-gdb/sim/m32c/trace.h

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/trace.h`
Header for the tracing layer, exposing `sim_disasm_init` and `sim_disasm_one`. It lets both standalone execution and possibly debug paths share the same disassembly frontend. Minimal surface, no extra state declared here.
