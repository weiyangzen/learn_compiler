# Research: sources/bpftrace/src/stdlib/include/linux/compiler_attributes.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/compiler_attributes.h`
- Purpose: canonical map of generic kernel attribute macros to compiler attributes, guarded by `__has_attribute` where needed.
- Important symbols: broad catalog including `__aligned`, `__always_inline`, `__assume_aligned`, `__cleanup`, `__copy`, `__diagnose_as`, `__compiletime_error`, `__printf`, `__malloc`, `noinline`, `__nonstring`, `fallthrough`, `__packed`, `__section`, `__used`, `__must_check`, `__disable_sanitizer_instrumentation`, `__weak`, `__fix_address`.
- Dependencies: none beyond compiler support for attributes and `__has_attribute`.
- Integration role: foundational attribute vocabulary used by `compiler_types.h`, sanitizer headers, and general kernel-style code.
- Risks/study notes: some macros intentionally degrade to empty definitions on unsupported compilers; consumers must not assume an attribute has effect just because the macro exists.
