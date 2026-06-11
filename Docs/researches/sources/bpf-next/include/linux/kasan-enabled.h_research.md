# Research: sources/bpf-next/include/linux/kasan-enabled.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kasan-enabled.h`
- Purpose: centralizes whether KASAN is runtime-switchable or compile-time constant.
- Important symbols: `DECLARE_STATIC_KEY_FALSE(kasan_flag_enabled)`, `kasan_enabled()`, `kasan_enable()`, `kasan_hw_tags_enabled()`.
- Dependencies: static key support and config combinations `CONFIG_ARCH_DEFER_KASAN`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN`.
- Integration role: many KASAN helpers gate their slow-path work on this function instead of open-coding config checks.
- Risks: semantics differ sharply by mode: some builds use a runtime static branch, others hardwire `IS_ENABLED(CONFIG_KASAN)`.
- Study notes: this is the small policy layer that `kasan.h` builds on.
