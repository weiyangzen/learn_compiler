# Research: sources/bpf-next/tools/objtool/arch/x86/include/arch/special.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/x86/include/arch/special.h`
- Purpose: Defines x86 metadata entry layouts for exception tables, jump labels, and alternatives.
- Important symbols: `EX_*`, `JUMP_*`, `ALT_*`.
- Dependencies: Consumed by generic special-section parsing and alternative handling.
- Integration role: Allows objtool to interpret x86 kernel patching metadata, especially alternatives with 14-byte entries.
- Risks: Alternative entry field offsets are ABI-sensitive and directly affect runtime patching analysis.
- Study notes: x86 `ALT_ENTRY_SIZE` differs from LoongArch/PowerPC and includes feature/length bytes at higher offsets.
