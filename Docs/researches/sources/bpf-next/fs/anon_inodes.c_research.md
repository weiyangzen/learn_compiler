# Research: sources/bpf-next/fs/anon_inodes.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/anon_inodes.c`
Purpose: shared infrastructure for anonymous-inode-backed files and fds used by many kernel subsystems. Important symbols are `anon_inode_getfile()`, `anon_inode_getfd()`, secure variants that allocate unique inodes with LSM labeling, and the special getattr path that masks `S_IFMT` for userland compatibility. Integration is with pseudo-fs mounting, file allocation, module refs, and security hooks; main risks are lifetime/ownership mistakes in callers and assuming singleton-inode behavior when a unique secure inode is actually required.
