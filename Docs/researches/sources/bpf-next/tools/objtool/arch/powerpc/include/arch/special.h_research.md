# Research: sources/bpf-next/tools/objtool/arch/powerpc/include/arch/special.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/powerpc/include/arch/special.h`
- Purpose: Declares PowerPC entry sizes/offsets for exception, jump-label, and alternative tables.
- Important symbols: `EX_*`, `JUMP_*`, `ALT_*`.
- Dependencies: Used by generic special-section parsing.
- Integration role: Bridges PowerPC kernel metadata layout into objtool’s cross-arch parser.
- Risks: These byte offsets are structure ABI. Any kernel-side layout drift requires synchronized objtool updates.
- Study notes: Shapes closely resemble LoongArch, except exception entries are 8 bytes instead of 12.
