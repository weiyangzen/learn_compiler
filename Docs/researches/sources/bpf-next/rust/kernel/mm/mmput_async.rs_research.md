# Research: sources/bpf-next/rust/kernel/mm/mmput_async.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/mm/mmput_async.rs`
- Purpose: alternate wrapper `MmWithUserAsync` identical to `MmWithUser` except refcount release uses `mmput_async`, making `ARef` destruction safe in atomic context.
- Important symbols/config: only built with `CONFIG_MMU`; `MmWithUser::into_mmput_async` is a zero-cost raw-pointer cast between compatible `ARef` types.
- Dependencies/integration: depends directly on `MmWithUser`, `ARef`, and `bindings::mmput_async`; this is a niche adaptation for callers with context constraints around sleeping destructors.
- Risks/study notes: safety depends entirely on layout/invariant compatibility between `MmWithUser` and `MmWithUserAsync`; semantics differ only at drop time, so misuse is mostly about choosing the wrong refcount flavor for the calling context.
