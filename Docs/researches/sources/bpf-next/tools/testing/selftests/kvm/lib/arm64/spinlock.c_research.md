# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/spinlock.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/spinlock.c`
- Purpose: minimal guest-side ARM64 spinlock implementation for shared library state.
- Key symbols: `spin_lock()` uses `ldaxr`/`stxr`; `spin_unlock()` uses `stlr`.
- Dependencies/integration: used by `gic.c` to serialize one-time distributor initialization across vCPUs.
- Risks/study notes: this is intentionally tiny and assumes a simple integer lock field. Memory ordering comes from acquire/release instructions, not external fences.
