# Research: sources/bpf-next/fs/coda/coda_linux.h

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/coda_linux.h`
Purpose: central Coda internal header for operation tables, helpers, and inode/fid accessors.
Key symbols: external op-table declarations, helper prototypes, `ITOC`, `coda_i2f`, `coda_i2s`, and inline `coda_flag_inode`.
Dependencies/integration: included across Coda source files; ties VFS callbacks to shared helpers and private inode state.
Risks/study notes: `coda_flag_inode` is the common invalidation primitive used throughout revalidation and cache purge paths.
