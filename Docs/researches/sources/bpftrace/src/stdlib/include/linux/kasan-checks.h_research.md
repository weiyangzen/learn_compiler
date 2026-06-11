# Research: sources/bpftrace/src/stdlib/include/linux/kasan-checks.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/kasan-checks.h`
- Purpose: lightweight access-check API surface for KASAN-aware code, with stubs when the relevant KASAN mode or instrumentation is absent.
- Important symbols: always-available `__kasan_check_read/__write` under software KASAN configs, and compilation-unit-local `kasan_check_read/__write` aliases or inline-true stubs depending on `__SANITIZE_ADDRESS__`.
- Dependencies: `linux/types.h`; relies on config macros `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, and sanitizer define `__SANITIZE_ADDRESS__`.
- Integration role: lets code explicitly validate accesses, including from files that disable KASAN instrumentation but still need runtime checks.
- Risks/study notes: comments explicitly say the `__kasan_*` entry points should not be used in headers; hardware tag-based KASAN does not need these annotations in the same way.
