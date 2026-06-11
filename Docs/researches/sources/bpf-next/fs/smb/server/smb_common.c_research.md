# Research: sources/bpf-next/fs/smb/server/smb_common.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/smb_common.c`
- Purpose: shared SMB server glue for dialect negotiation, request classification, SMB1 fallback handling, directory `"."/".."` enumeration, 8.3 shortname mangling, share-mode conflict checks, credential override, and generic access-mask expansion.
- Important symbols: `smb1_protos`/`smb2_protos` map internal protocol enums to wire names/IDs; `ksmbd_verify_smb_message()` distinguishes SMB2 vs SMB1 negotiate; `ksmbd_lookup_dialect_by_name()`/`_by_id()` implement negotiate selection; `ksmbd_smb_negotiate_common()` upgrades SMB1 negotiate into SMB2 when possible; `ksmbd_extract_shortname()` generates mangled DOS names; `ksmbd_smb_check_shared_mode()` enforces Windows share semantics; `__ksmbd_override_fsids()` swaps `fsuid`/`fsgid` and supplemental groups for VFS access.
- Dependencies: relies on wire structs from `smb1pdu`/`smb2pdu`, global `server_conf`, connection/session/share objects, VFS attribute helper `ksmbd_vfs_fill_dentry_attrs()`, Unicode conversion `smbConvertToUTF16()`, and credential helpers from the kernel.
- Integration role: central utility layer used by transport/connection/request paths before dispatch, by directory query code for synthetic entries, and by VFS/open paths for access/share validation and impersonation.
- Risks: protocol parsing is length-sensitive and split across SMB1/SMB2 branches; `supported_protocol()` treats `SMB2X_PROT` specially and is easy to misread; shortname checksum/mangling intentionally differs from Windows; `set_smb1_rsp_status()` suppresses responses instead of encoding SMB1 status; share-mode logic has subtle stream-vs-file exceptions.
- Study notes: trace `ksmbd_smb_negotiate_common()` into SMB2 server init; compare `FILE_GENERIC_*` mapping here with ACL code and open-path access checks; review how `work->saved_cred` is paired with `ksmbd_revert_fsids()`.
