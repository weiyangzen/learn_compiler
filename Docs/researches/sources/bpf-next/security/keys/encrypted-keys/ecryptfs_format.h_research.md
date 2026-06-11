# Research: sources/bpf-next/security/keys/encrypted-keys/ecryptfs_format.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/encrypted-keys/ecryptfs_format.h`
- Purpose: declarations/constants for eCryptfs-format helpers.
- Important symbols: `PGP_DIGEST_ALGO_SHA512`, plus function prototypes.
- Dependencies/config: depends on `linux/ecryptfs.h`.
- Integration role: shared header between `encrypted.c` and any other eCryptfs-integrated key code.
- Risks/study notes: constant mirrors PGP digest numbering, so correctness depends on external convention.
