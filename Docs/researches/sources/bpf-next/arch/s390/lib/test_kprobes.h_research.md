# Research: sources/bpf-next/arch/s390/lib/test_kprobes.h

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/test_kprobes.h`
- Purpose: shared declarations for the kprobe offset selftests.
- Important symbols: extern offset symbols for each assembly fixture target.
- Dependencies: generated/defined by `test_kprobes_asm.S`.
- Integration role: lets the C KUnit test refer to assembly-computed bad offsets.
- Risks: none beyond keeping fixture names synchronized.
- Study notes: minimal ABI bridge between the C test and assembly fixtures.
