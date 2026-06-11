# Research: sources/bpftrace/src/stdlib/include/asm/arm/errno.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm/errno.h`
Purpose: ARM-local errno table for the embedded headers; content matches the generic Linux numbering. Important symbols: the extended `E*` defines layered on `asm-generic/errno-base.h`. Dependencies: generic base errno header. Integration: satisfies `<asm/errno.h>` includes for ARM-targeted builds. Risks/study notes: even when identical to generic today, arch-local copies can drift from upstream and must preserve exact numeric ABI.
