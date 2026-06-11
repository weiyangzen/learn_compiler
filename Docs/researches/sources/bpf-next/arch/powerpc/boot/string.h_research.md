# Research: sources/bpf-next/arch/powerpc/boot/string.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/string.h`
Purpose: declarations for local string/memory primitives. Role: freestanding API header consumed across boot code. Risks/study: prototypes use `unsigned long` for `memcpy/memmove` length to match local assembly.
