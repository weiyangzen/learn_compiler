# Research: sources/bpf-next/arch/s390/lib/test_kprobes_asm.S

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/test_kprobes_asm.S`
- Purpose: assembly fixtures used by the kprobe registration selftests.
- Important symbols: `KPROBES_TARGET_START/END` macros define probe targets and companion `*_offs` data symbols; targets model odd address, 4-byte instruction interior, and both halves of a 6-byte instruction.
- Dependencies: s390 linkage/ftrace macros.
- Integration role: provides precise byte offsets that should be rejected by kprobe registration logic.
- Risks: fixture correctness depends on exact instruction encodings and label placement.
- Study notes: `SYM_DATA(name##_offs, .quad 1b - name)` is how the assembly calculates the forbidden offset exposed to C.
