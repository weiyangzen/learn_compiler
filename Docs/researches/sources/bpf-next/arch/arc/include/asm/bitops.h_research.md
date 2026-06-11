# Research: sources/bpf-next/arch/arc/include/asm/bitops.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/bitops.h`
ARC bit-scan helpers with ISA-specific implementations. ARCompact defines `clz`, `fls`, `ffs`, `__fls`, `__ffs`; ARCv2 uses `fls.f`/`ffs.f` or builtins. It then includes generic hweight/lock/atomic/non-atomic helpers. Risk: one macro uses `FIELD_u6(word) FIELDC(word)` elsewhere in the disasm header, but this file itself looks consistent; main thing to study is differing zero-result semantics.
