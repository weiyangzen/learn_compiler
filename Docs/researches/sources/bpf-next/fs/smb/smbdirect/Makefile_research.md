# Research: sources/bpf-next/fs/smb/smbdirect/Makefile

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/smbdirect/Makefile`
- Purpose: build manifest for the `smbdirect` library objects.
- Important symbols/configuration: produces `smbdirect.o` from `socket.o`, `connection.o`, `mr.o`, `rw.o`, `debug.o`, `connect.o`, `listen.o`, `accept.o`, `devices.o`, and `main.o`.
- Dependencies: conditioned on `CONFIG_SMBDIRECT`.
- Integration role: shows that SMB Direct support is factored as a standalone subsystem reused by the server transport wrapper.
- Risks: object ordering can matter for init/exports only if the subsystem relies on link-time arrangement, but nothing visible here suggests special handling.
- Study notes: use this file to identify which lower-level RDMA components exist outside the ksmbd server subtree.
