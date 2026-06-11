# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/asm-offsets.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/asm-offsets.h`
Purpose: constant offsets and signal numbers consumed by arm64 FP assembly tests. Important symbols are offsets like `sa_sz`, `sa_flags`, `ucontext_regs`, and signal constants. Integration role: decouples assembly from struct layout literals, likely matching the local ABI expectations of the assembly-only tests. Study note: this is effectively generated/support metadata rather than executable logic.
