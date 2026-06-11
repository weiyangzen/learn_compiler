# Research: sources/binutils-gdb/gas/config/tc-z8k.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/tc-z8k.h`
Minimal target header for Z8000 GAS: big-endian target, `coff-z8k` object format, no adjustable fixups, a listing banner, and no custom operand hook logic. It exists mainly to bind generic GAS to `tc-z8k.c`. The risk is that very little is explicit here, so most semantics live in source rather than config; `RELOC_32 1234` also looks like a local compatibility placeholder rather than a real relocation definition.
