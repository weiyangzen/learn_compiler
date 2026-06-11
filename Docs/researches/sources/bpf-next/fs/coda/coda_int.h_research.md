# Research: sources/bpf-next/fs/coda/coda_int.h

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/coda_int.h`
Purpose: small internal declarations for module-global Coda state and init/fsync helpers.
Key symbols: `coda_fs_type`, timeout/fake-statfs globals, inode-cache init/destroy, `coda_fsync`, and optional sysctl init/cleanup wrappers.
Dependencies/integration: mostly glue between module init code and other Coda compilation units.
Risks/study notes: tiny header, but it shows `CONFIG_SYSCTL` is the only notable compile-time variation here.
