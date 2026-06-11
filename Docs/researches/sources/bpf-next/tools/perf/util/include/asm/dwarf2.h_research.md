# Research: sources/bpf-next/tools/perf/util/include/asm/dwarf2.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/include/asm/dwarf2.h`
- Purpose: dummy DWARF CFI macro header for assembly sources reused in tools/perf.
- Important symbols: `CFI_STARTPROC`, `CFI_ENDPROC`, `CFI_REMEMBER_STATE`, `CFI_RESTORE_STATE` all expand to nothing.
- Dependencies: none.
- Integration role: lets userspace build x86 assembly files without kernel DWARF annotation machinery.
- Risks: drops unwind annotations entirely; acceptable for buildability, but unsuitable if tools-side unwinding ever expects these assembler CFI records.
- Study notes: another portability shim.
