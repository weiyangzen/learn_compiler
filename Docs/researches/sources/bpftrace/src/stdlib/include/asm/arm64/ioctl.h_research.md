# Research: sources/bpftrace/src/stdlib/include/asm/arm64/ioctl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm64/ioctl.h`
Purpose: arm64-local copy of the generic ioctl encoding macros. Important symbols: `_IOC_*`, `_IO*` helper family. Dependencies: preprocessor only. Integration: allows embedded sources to include `<asm/ioctl.h>` without an external sysroot. Risks/study notes: like other copied arch headers, correctness depends on staying aligned with upstream ABI expectations.
