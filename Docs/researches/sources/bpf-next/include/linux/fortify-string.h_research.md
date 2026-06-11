# Research: sources/bpf-next/include/linux/fortify-string.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/fortify-string.h`
- Purpose: fortified wrapper layer over common string/memory APIs, adding compile-time diagnostics and runtime bounds checks.
- Important symbols/config:
  - Core macros/types: `__FORTIFY_INLINE`, `FORTIFY_REASON*`, `enum fortify_func`, panic/warn hooks.
  - Underlying function selection differs for KASAN/KMSAN/non-sanitized builds.
  - Overloaded wrappers for `strncpy`, `strnlen`, `strlen`, `sized_strscpy`, `strlcat`, `strcat`, `strncat`, `memset`, `memcpy`, `memmove`, `memscan`, `memcmp`, `memchr`, `memchr_inv`, `kmemdup_noprof`, `strcpy`.
  - `unsafe_memcpy()` is an escape hatch without checking.
  - Uses object-size intrinsics (`__member_size`, `__struct_size`, pass-object-size attrs) heavily.
- Dependencies: compiler support, bug/const/limits headers, sanitizer config, allocation hooks.
- Integration role: foundational hardening header that transparently replaces libc-like primitives throughout the kernel.
- Risks: behavior depends strongly on compiler builtin accuracy and sanitizers; field-vs-struct object size mismatches can warn or panic. `unsafe_memcpy()` is intentionally unguarded and relies entirely on caller discipline.
- Study notes: this file is both API and policy. The comment matrix around `memcpy()` is the clearest summary of current mitigation coverage and gaps.
