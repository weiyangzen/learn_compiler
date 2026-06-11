# Research: sources/bpf-next/tools/lib/perf/include/internal/rc_check.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/rc_check.h`
- Purpose: sanitizer-assisted reference-count checking layer that can interpose an extra heap allocation around refcounted objects.
- Important symbols: `DECLARE_RC_STRUCT`, `RC_STRUCT`, `ADD_RC_CHK`, `RC_CHK_ACCESS`, `RC_CHK_FREE`, `RC_CHK_GET`, `RC_CHK_PUT`, `RC_CHK_EQUAL`.
- Configuration: enabled automatically under ASan/LSan-related defines via `REFCNT_CHECKING`.
- Integration role: lets internal refcounted types behave normally in production while turning leaks/double-puts/use-after-put into sanitizer-visible failures in checked builds.
- Risks/study notes: object identity may differ between checked and unchecked builds; callers must consistently use RC macros, not raw struct assumptions.
