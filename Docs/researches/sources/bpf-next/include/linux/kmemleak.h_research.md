# Research: sources/bpf-next/include/linux/kmemleak.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kmemleak.h`
- Purpose: subsystem integration hooks for kmemleak, the kernel memory leak detector.
- Important symbols/config: `CONFIG_DEBUG_KMEMLEAK` enables real tracking functions for slab, vmalloc, percpu, physical allocations, explicit scan/ignore annotations, and trace updates. Without it, all helpers inline away.
- Integration role: allocators and special subsystems call these helpers to tell kmemleak about allocations/frees or to suppress/shape scanning. `kmemleak_alloc_recursive()` and `kmemleak_free_recursive()` honor `SLAB_NOLEAKTRACE`.
- Risks/study notes: this API is annotation-heavy and easy to misuse if lifecycle hooks are incomplete. `kmemleak_erase()` only nulls a pointer variable; it does not interact with kmemleak state directly, so its name is easy to misread.
