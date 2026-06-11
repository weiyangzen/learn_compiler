# Research: sources/bpf-next/rust/kernel/mm.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/mm.rs`
- Purpose: wrappers for `mm_struct` with explicit refcount semantics: `Mm` for `mmgrab` ownership and `MmWithUser` for nonzero `mm_users`/`mmget` ownership, plus read-lock guards for VM lookup.
- Important symbols/config: `AlwaysRefCounted` impls map to `mmgrab`/`mmdrop` and `mmget`/`mmput`; `mmget_not_zero` upgrades `&Mm` to `ARef<MmWithUser>`; `lock_vma_under_rcu` is `CONFIG_PER_VMA_LOCK`-gated; `mmap_read_lock`/`trylock` return `MmapReadGuard`.
- Dependencies/integration: works with `ARef`, `virt::VmaRef`, and C mm locking APIs; this module is the lifetime/lock façade other Rust MM abstractions build on.
- Risks/study notes: destructor of `ARef<Mm>`/`ARef<MmWithUser>` may sleep; `NotThreadSafe` on guards encodes same-thread unlock requirements; callers must distinguish “refcounted mm object exists” from “mm_users is nonzero and VMA access is legal”.
