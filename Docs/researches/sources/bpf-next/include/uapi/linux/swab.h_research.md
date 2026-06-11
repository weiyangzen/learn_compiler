# Research: sources/bpf-next/include/uapi/linux/swab.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/swab.h`
Purpose: byte/word swap helpers exported to userspace and shared headers. Important symbols: constant-foldable `___constant_*` macros, inline fallback functions, `__swab*`/`__swah*` pointer and in-place variants, and arch hooks from `<asm/swab.h>`/`<asm/bitsperlong.h>`; depends on `<linux/types.h>` and `<linux/stddef.h>`. Integration role: low-level endian conversion layer that optimizes constants while allowing arch overrides. Risks/study: builtins vs arch helpers vs fallback paths differ, pointer variants assume natural alignment, and `__BITS_PER_LONG` changes `__swab(unsigned long)` behavior.
