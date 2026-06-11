# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-trap.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-trap.c`
Purpose: regression test for inadvertent endian flip on trap taken in TM when FP/VEC are unavailable. It uses two pinned threads (`ping`/`pong`) to force context switches until FP/VEC state overflows, then executes carefully chosen instruction sequences whose interpretation differs under opposite endianness; the trap handler examines/modifies MSR.LE and NIP to classify success. Dependencies: pthread affinity, signals, TM, and low-level ucontext register access. Integration role: targets a very specific TM + unavailable-exception + signal-return bug. Risks/study notes: the inline-asm comment block is the essential map; understanding “native” vs “opposite” instruction decoding is the whole test.
