# Research: sources/bpf-next/include/linux/jump_label_ratelimit.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/jump_label_ratelimit.h`
- Purpose: extends static keys with deferred decrement/rate-limited disable support to avoid excessive code patching churn.
- Important symbols: `struct static_key_deferred`, typed deferred wrappers, `DEFINE_STATIC_KEY_DEFERRED_TRUE/FALSE`, `static_key_slow_dec_deferred`, `static_branch_slow_dec_deferred`, `jump_label_rate_limit()`.
- Dependencies: `jump_label.h`, `workqueue.h`, delayed work support, `CONFIG_JUMP_LABEL`.
- Integration role: intended for user-facing toggles or bursty enable/disable patterns where immediate patching would be too expensive.
- Risks: only meaningful under `CONFIG_JUMP_LABEL`; fallback stubs preserve API shape but not deferred behavior.
- Study notes: deferred wrappers embed both the key and its delayed-work state, so lifetime rules are tied to the containing object.
