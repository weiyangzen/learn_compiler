# Research: sources/bpf-next/include/asm-generic/bitops/fls.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/fls.h`
- Purpose: generic 32-bit `fls()` fallback returning 1-based position of the most-significant set bit, with `0 -> 0`.
- Key symbols: `generic_fls()`, `fls(x)` alias when `__HAVE_ARCH_FLS` is absent; implementation is a branchy binary search over fixed masks.
- Dependencies/integration: pure inline helper intended for `linux/bitops.h` consumers; assumes 32-bit `unsigned int`.
- Risks/study notes: semantics are intentionally Linux-specific, not C builtin semantics; callers must remember result is 1-based.
