# Research: sources/bpf-next/fs/smb/server/mgmt/ksmbd_ida.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/ksmbd_ida.c`
- Purpose: small wrappers around Linux IDA allocation for SMB-specific ID constraints.
- Important symbols: `ksmbd_acquire_smb2_tid()`, `ksmbd_acquire_smb2_uid()`, `ksmbd_acquire_async_msg_id()`, generic `ksmbd_acquire_id()` / `ksmbd_release_id()`.
- Dependencies: Linux IDA API and `KSMBD_DEFAULT_GFP`.
- Integration role: enforces protocol-reserved ID exclusions centrally instead of scattering raw `ida_alloc*()` calls.
- Risks: `ksmbd_acquire_smb2_uid()` special-cases `0xFFFE` only after allocation, causing a second allocation without freeing the reserved result; that is intentional only if `0xFFFE` must stay permanently unavailable.
- Study notes: TIDs use a huge valid range excluding `0xFFFFFFFF`-style reserved endpoint; async IDs and generic IDs have no SMB-specific exclusions here.
