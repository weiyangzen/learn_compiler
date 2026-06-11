# Research: sources/bpf-next/drivers/md/dm-cache-metadata.h

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-cache-metadata.h`
- Purpose: public metadata interface and constants for DM cache metadata consumers.
- Important symbols/configuration: `DM_CACHE_METADATA_BLOCK_SIZE`, size limits/warning constants, compat flag masks (`DM_CACHE_FEATURE_*_SUPP`, all currently zero), API for open/close, resize, discard loading, mapping mutation/loading, dirty bits, stats, hints, commit, read-only toggles, abort, and “clean when opened” query.
- Dependencies: block-type wrappers, `dm-cache-policy-internal.h`, and metadata space-map definitions.
- Integration role: defines the contract between the cache target/policy code and the persistent metadata backend.
- Risks: feature masks being zero means any future on-disk feature expansion must be wired through these masks carefully. API users must respect transaction sequencing around `dm_cache_commit()` and understand that `dm_cache_metadata_abort()` may transition the object into permanent failure.
- Study notes: the header comment explains hint persistence clearly: hints are policy-scoped, may be lost on policy change, and are not crash-stable.
