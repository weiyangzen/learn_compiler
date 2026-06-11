# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/asm-utils.S

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/asm-utils.S`
Purpose: reusable assembly utility library for low-level arm64 FP tests. Important symbols are printing helpers (`putc`, `puts`, `putdec`, `putdecn`, `puthexb`, `dumphex`) and trivial memory helpers (`memcpy`, `memfill_*`, `memclr`). Integration role: gives assembly-only tests enough I/O and buffer manipulation support without libc. Study note: all helpers use raw syscalls and simple byte loops, so they are predictable but intentionally unsophisticated.
