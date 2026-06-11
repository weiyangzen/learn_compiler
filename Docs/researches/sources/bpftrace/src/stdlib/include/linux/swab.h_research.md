# Research: sources/bpftrace/src/stdlib/include/linux/swab.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/linux/swab.h`
Purpose: vendored byte-swap/word-swap helpers from Linux UAPI. Important symbols: constant-folding macros (`___constant_swab*`, `___constant_swah*`), inline helpers (`__fswab*`), public macros (`__swab16/32/64`, `__swahw32`, `__swahb32`), plus pointer/in-place variants. Dependencies: `<linux/types.h>`, `<linux/stddef.h>`, `<asm/bitsperlong.h>`, `<asm/swab.h>`, compiler builtins, and optional arch overrides (`__arch_swab*`). Integration role: gives BPF-side code endian helpers without relying on libc headers. Risks/study notes: behavior depends on arch override macros and `__BITS_PER_LONG`; the pointer helpers assume natural alignment, which matters in verifier-safe BPF memory access patterns.
