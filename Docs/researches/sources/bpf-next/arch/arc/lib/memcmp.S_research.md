# Research: sources/bpf-next/arch/arc/lib/memcmp.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/lib/memcmp.S`
This is a hand-optimized `memcmp` for ARC, with wordwise and bytewise paths, endianness-specific compare extraction, ZOL loops, and ARCv2 loop-structure workarounds because ARCv2 disallows a branch as the last ZOL instruction. It depends on ARC register/loop semantics and returns signed difference semantics as expected by C. Integration role is core string/memory comparison, exported for modules too. Risk: the control flow is dense and highly ISA-sensitive; off-by-one or endian mistakes would be pervasive.
