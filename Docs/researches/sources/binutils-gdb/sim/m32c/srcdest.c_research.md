# Research: sources/binutils-gdb/sim/m32c/srcdest.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/srcdest.c`
Addressing-mode decoder and generic source/destination accessor layer for M32C instructions. It parses displacement bytes from the instruction stream (`disp8/16/20/24`), supports indirect/indexed forms via global decode modifiers, maps many encoded modes to `srcdest` structs, and provides `get_src`/`put_dest` plus bit-addressing helpers. Dependencies are tight with `cpu.h` and `mem.h`, and generated opcode decoders likely call into these helpers. Risks: decode behavior depends on mutable globals (`src_indirect`, `dest_indirect`, addends), so correct sequencing in generated code matters; several mode tables are dense and architecture-specific, making this a prime audit target for addressing bugs.
