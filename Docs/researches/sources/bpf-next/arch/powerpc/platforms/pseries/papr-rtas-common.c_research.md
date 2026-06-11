# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-rtas-common.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-rtas-common.c`
- Purpose: common infrastructure for sequence-based RTAS miscdevice interfaces that prefetch data into immutable blobs.
- Important symbols/config: `struct papr_rtas_blob` helpers, `papr_rtas_blob_generate()`, `papr_rtas_run_sequence()`, `papr_rtas_retrieve()`, `papr_rtas_setup_file_interface()`, `papr_rtas_sequence_should_stop()`, common read/release/seek handlers.
- Dependencies: anon-inode file creation, `kvrealloc`/`kvfree`, current task signal state, sequence callbacks supplied by feature-specific drivers.
- Integration role: used by `papr-indices.c`, `papr-phy-attest.c`, and similar code to hide retry/restart logic and expose RTAS results as read-only file descriptors.
- Risks: blob generation accumulates all sequence data in memory before returning an FD, so large outputs scale with total payload size; `-EAGAIN` retry semantics assume sequence restart is transient.
- Study notes: stopping logic distinguishes initial state from a true `RTAS_SEQ_COMPLETE`; `papr_rtas_setup_file_interface()` frees the blob only if anon-inode creation fails.
