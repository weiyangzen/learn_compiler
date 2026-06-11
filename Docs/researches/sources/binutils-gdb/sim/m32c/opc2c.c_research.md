# Research: sources/binutils-gdb/sim/m32c/opc2c.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/opc2c.c`
Build-time generator that converts `.opc` instruction description files into C decode/semantics code for the M32C minisim. It parses opcode comment blocks, variable fields, optional `VARY` constraints, and attached semantic source lines into `opcode`/`Vary` structures; builds a nested `Indirect[256]` decision tree; then emits `GETBYTE`/`switch`-based decode code and shared semantics labels. Dependencies are only libc and build environment, but this tool directly shapes generated execution sources listed in `local.mk`. Risks/study notes: it intentionally leaks memory, uses many globals/static buffers, and the generator logic is the real source of truth for opcode decoding collisions or aliasing.
