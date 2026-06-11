# Research: sources/bpftrace/src/stdlib/include/asm/mips/types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/mips/types.h`
Purpose: selects between `int-l64.h` and `int-ll64.h` for MIPS userspace depending on ABI and `__SANE_USERSPACE_TYPES__`. Important symbols/configuration: `_MIPS_SZLONG`, `__SANE_USERSPACE_TYPES__`, and the chosen integer-type include. Dependencies: MIPS ABI macros and generic integer headers. Integration: MIPS needs more nuanced type selection than most other arches, and this header captures that policy. Risks/study notes: type-family selection here can change the meaning of standard-width aliases for consumers.
