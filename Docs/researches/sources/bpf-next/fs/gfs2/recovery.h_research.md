# Research: sources/bpf-next/fs/gfs2/recovery.h

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/recovery.h`
- Purpose: Recovery subsystem declarations and a tiny block-increment helper for circular journals.
- Important symbols/configuration: inline `gfs2_replay_incr_blk`; replay/revoke/recovery prototypes; exported `gfs2_recovery_wq`.
- Dependencies: `incore.h` and the journal descriptor layout.
- Integration role: Connects recovery logic to replay consumers (`lops.c`, `lock_dlm.c`, mount code).
- Risks: Small surface area; most risk is in callers assuming the circular block helper or replay helpers enforce more validation than they do.
- Study notes: Useful as a checklist of the recovery subsystem’s externally visible entrypoints.
