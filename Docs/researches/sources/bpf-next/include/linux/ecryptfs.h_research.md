# Research: sources/bpf-next/include/linux/ecryptfs.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/ecryptfs.h`
Shared kernel/userspace ABI header for eCryptfs authentication/session-key material and feature/version flags. Important symbols are the `ECRYPTFS_VERSIONING_*` feature bits, cipher IDs, and the packed token structs `ecryptfs_session_key`, `ecryptfs_password`, `ecryptfs_private_key`, and `ecryptfs_auth_tok`. Integration role is the control/data contract for mount helpers, key management, and on-disk file-format negotiation. Risks/study notes: many sizes are fixed and externally visible, several fields contain expanded-hex signatures rather than raw bytes, and `struct ecryptfs_auth_tok` is packed so layout compatibility is critical.
