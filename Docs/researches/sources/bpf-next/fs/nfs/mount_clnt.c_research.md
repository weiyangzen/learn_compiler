# Research: sources/bpf-next/fs/nfs/mount_clnt.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/mount_clnt.c`
Implements the in-kernel MOUNT protocol client for obtaining initial NFS filehandles and auth flavor lists. Important symbols are `nfs_mount()`, XDR encode/decode helpers for v1/v3 mount replies, status translation tables (`mnt_errtbl`, `mnt3_errtbl`), and the `mnt_program`/`mnt_version{1,3}` RPC descriptors. Dependencies are SUNRPC client creation/calls, NFS filehandle structs, timeout initialization from `internal.h`, and XDR stream helpers. Integration role: pre-NFS-RPC bootstrap path used during mount setup to fetch export root handles and available auth flavors. Risks/study notes: path length is capped by `MNTPATHLEN`; v3 auth flavor lists are truncated to `NFS_MAX_SECFLAVORS` and caller-provided capacity; if the server omits flavors, the client fakes a permissive list with `RPC_AUTH_NULL`; decode paths intentionally map wire status codes to client errno tables rather than assuming server errno identity.
