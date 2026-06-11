# Research: sources/bpf-next/lib/string.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/string.c`
- Purpose: generic fallback implementations for common C string/memory primitives and some kernel-specific helpers like `sized_strscpy()` and `memchr_inv()`.
- Important symbols: many libc-style exports (`str*`, `mem*`), plus `sized_strscpy()`, `stpcpy()`, and `memchr_inv()`. Most are conditionally compiled under `__HAVE_ARCH_*` guards.
- Dependencies/config: architecture headers for page size, word-at-a-time scanning, unaligned access, `CONFIG_DCACHE_WORD_ACCESS`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, and `CONFIG_KMSAN`.
- Integration role: baseline implementation when architecture-specific optimized versions are absent; also supplies semantics that fortify and other wrappers build on.
- Risks: semantics are intentionally low-level and sometimes unsafe by design (`strcpy`, `stpcpy`, `strlcat` assumes destination length invariant). `sized_strscpy()` has tricky fast-path constraints around alignment, page boundaries, and KMSAN.
- Study notes: most functions are straightforward reference implementations; the dense part worth studying is `sized_strscpy()` and the fast `memcmp()`/`memchr_inv()` word-at-a-time behavior.
