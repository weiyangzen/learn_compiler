# Research: sources/bpf-next/fs/nilfs2/segment.h

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/segment.h`
- Purpose: shared declarations for recovery and segment-constructor subsystems.
- Important symbols: `struct nilfs_recovery_info` stores search/roll-forward state; `struct nilfs_cstage` tracks collection progress across retries; `struct nilfs_segsum_pointer` is a moving cursor inside segment-summary blocks; `struct nilfs_sc_info` is the full log-writer state object.
- State/configuration: `NILFS_SC_*` flags mark dirty metadata, unclosed logical segments, super-root completion, prior flush requests, and delta presence; timeout/watermark defaults (`NILFS_SC_DEFAULT_TIMEOUT`, `NILFS_SC_DEFAULT_SR_FREQ`, `NILFS_SC_DEFAULT_WATERMARK`) tune background construction.
- Dependencies: VFS, workqueues, buffer heads, `nilfs.h`.
- Integration role: defines the internal ABI consumed by `segment.c`, `recovery.c`, and callers such as `super.c`.
- Risks/study notes: `struct nilfs_sc_info` is large and stateful; understanding its lifecycle is key to following writer-thread behavior and GC interaction.
