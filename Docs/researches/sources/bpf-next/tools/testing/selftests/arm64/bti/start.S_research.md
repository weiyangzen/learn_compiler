# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/start.S

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/start.S`
Purpose: freestanding process entry point for BTI tests. Important symbols are `_start`, which passes the initial stack pointer to `start`, and `emit_aarch64_feature_1_and` to stamp ELF properties. Integration role: replaces libc startup and propagates BTI metadata into the binary. Study note: almost all runtime setup lives in C; this file only bridges into it.
