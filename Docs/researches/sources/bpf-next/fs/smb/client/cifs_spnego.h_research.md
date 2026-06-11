# Research: sources/bpf-next/fs/smb/client/cifs_spnego.h

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_spnego.h`
- Purpose: declarations and message-format definition for CIFS SPNEGO upcalls.
- Important symbols/configuration: `CIFS_SPNEGO_UPCALL_VERSION` is `2`; `struct cifs_spnego_msg` carries version, flags, session-key length, secblob length, and trailing data; exports `cifs_spnego_key_type` and `cifs_get_spnego_key()`.
- Dependencies: keyring types and CIFS session/server types from included headers.
- Integration role: shared contract between kernel CIFS code and the userspace/key payload format expected by SPNEGO helpers.
- Risks: structure layout and version are part of the upcall ABI; callers must interpret trailing `data[]` using the two explicit length fields.
- Study notes: comments make clear the helper is expected to concatenate `SessKey` and `SecBlob` into the flexible payload.
