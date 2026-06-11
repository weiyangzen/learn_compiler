# Research: sources/bpf-next/lib/math/div64.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/div64.c`
- Purpose: generic kernel division/multiply-divide helpers, especially for 32-bit architectures lacking efficient native 64-bit division.
- Important symbols/configuration: conditional implementations for `__div64_32`, `div_s64_rem`, `div64_u64_rem`, `div64_u64`, `div64_s64`, `iter_div_u64_rem`, and `mul_u64_add_u64_div_u64`; large parts are guarded by `BITS_PER_LONG == 32`, weak-symbol overrides, and macro redefinition hooks.
- Dependencies: bit/log helpers (`fls`, `__builtin_clzll`), `do_div`, math64 interfaces, and optional native `__int128`.
- Integration role: central arithmetic backend used widely by kernel code and re-included by the test module to validate generic fallback paths.
- Risks/study notes: many interfaces are designed to be overridden by architecture code or by local macro renaming; the long-division path in `mul_u64_add_u64_div_u64()` has overflow/saturation behavior that callers must understand.
