# Research: sources/bpf-next/include/linux/bio-integrity.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bio-integrity.h`
- Purpose: block-layer integrity payload API layered on top of `struct bio`.
- Important symbols: `enum bip_flags`; `struct bio_integrity_payload` with its own iterator and `bio_vec` array; iteration macros; access helpers `bio_integrity`, `bio_integrity_flagged`, seed accessors, alloc/map/add/clone/advance/trim routines, and filesystem-facing helpers `fs_bio_integrity_*`.
- Dependencies: `bio.h`, and extensive config gating on `CONFIG_BLK_DEV_INTEGRITY`.
- Integration role: enables per-bio metadata such as protection information / integrity tags to travel with block I/O, including user mapping and filesystem generation/verification.
- Risks: semantics differ sharply when integrity support is disabled; many helpers become stubs or `-EINVAL`. `bio_integrity()` only returns non-NULL when `REQ_INTEGRITY` is set, so callers must not assume `bi_integrity` alone is authoritative.
- Study notes: study alongside `bio.h`; the separate `bip_iter`/`bip_vec` model mirrors normal bio payload iteration, which helps explain cloning and advancement behavior.
