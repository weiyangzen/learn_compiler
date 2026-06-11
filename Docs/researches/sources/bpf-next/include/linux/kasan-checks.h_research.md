# Research: sources/bpf-next/include/linux/kasan-checks.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kasan-checks.h`
- Purpose: lightweight header exposing explicit KASAN read/write check hooks and compilation-mode-sensitive wrappers.
- Important symbols: `__kasan_check_read()`, `__kasan_check_write()`, `kasan_check_read()`, `kasan_check_write()`.
- Dependencies: KASAN config mode (`GENERIC`, `SW_TAGS`) and `__SANITIZE_ADDRESS__`.
- Integration role: lets code that is uninstrumented or selectively instrumented still ask KASAN to validate a memory access.
- Risks: header comment explicitly warns not to use `__kasan_check_*` in headers; the public distinction is “always available runtime hook” vs “only valid when this TU is sanitized.”
- Study notes: hardware tag KASAN optimizes these away; `kasan_check_byte()` in `kasan.h` is the more universal access check.
