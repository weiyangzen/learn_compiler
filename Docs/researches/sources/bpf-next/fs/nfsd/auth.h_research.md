# Research: sources/bpf-next/fs/nfsd/auth.h

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/auth.h`
- Purpose: Minimal public declaration for NFSD credential switching.
- Important symbols/configuration: Declares `nfsd_setuser`.
- Dependencies/integration: Included by NFSD code that needs to execute VFS operations under client credentials.
- Risks/study notes: The brevity is intentional; all policy lives in `auth.c`.
