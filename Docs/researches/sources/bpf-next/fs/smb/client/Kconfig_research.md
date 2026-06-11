# Research: sources/bpf-next/fs/smb/client/Kconfig

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/Kconfig`
- Purpose: configuration surface for the CIFS/SMB client, its legacy protocol support, security features, caching, RDMA, compression, and tests.
- Important symbols/configuration: `CIFS` selects broad crypto, keyring, DNS, ASN.1, and netfs support; `CIFS_ALLOW_INSECURE_LEGACY` gates SMB1/SMB2.0 paths; `CIFS_UPCALL`, `CIFS_DFS_UPCALL`, and `CIFS_SWN_UPCALL` enable userspace-assisted auth/name-resolution/witness flows; `CIFS_SMB_DIRECT`, `CIFS_FSCACHE`, `CIFS_ROOT`, and `CIFS_COMPRESSION` gate optional transport/caching features; `SMB1_KUNIT_TESTS` depends on legacy support.
- Dependencies: standard networking plus selected crypto and helper subsystems; several options depend on module-vs-builtin combinations (`CIFS_FSCACHE`, `CIFS_SMB_DIRECT`).
- Integration role: compile-time feature matrix for most client-side behavior seen in the adjacent source files.
- Risks: insecure legacy protocols stay enabled by default; many helpers rely on userspace daemons/upcalls, so enabling the config does not guarantee runtime functionality; options like debug key dumping are explicitly unsafe.
- Study notes: Kconfig help text is unusually operational, documenting protocol dialect expectations and intended deployment environments.
