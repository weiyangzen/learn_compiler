# Research: sources/bpf-next/fs/smb/client/smbdirect.h

Source group: `group-003666-3853acfbe093`
Grouped report: `Docs/researches/groups/group-003666-3853acfbe093_research.md`

## `sources/bpf-next/fs/smb/client/smbdirect.h`
- Purpose: conditional public interface for SMBDirect support.
- Important symbols/configuration:
  - `cifs_rdma_enabled(server)` macro exposes whether RDMA is active.
  - Declares tunables and the thin `struct smbd_connection { struct smbdirect_socket *socket; }`.
  - Exposes connection/send/recv/MR APIs and `smbd_debug_proc_show()`.
  - Under `#else`, provides stubbed no-op/error-return versions when `CONFIG_CIFS_SMB_DIRECT` is disabled.
- Dependencies: includes `cifsglob.h` and `linux/smbdirect.h` only in the enabled path.
- Integration role: isolates callers from build-time SMBDirect availability; `smb2pdu.c` can compile the same call sites with either real or stub behavior.
- Risks:
  - Stub API returns generic failure values (`NULL`, `-1`), so callers must always gate or handle disabled builds safely.
- Study notes: the header mostly documents the contract surface; behavior lives in `smbdirect.c` and in call sites guarded by `CONFIG_CIFS_SMB_DIRECT`.
