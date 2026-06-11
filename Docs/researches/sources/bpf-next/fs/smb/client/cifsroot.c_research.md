# Research: sources/bpf-next/fs/smb/client/cifsroot.c

Source group: `group-003658-e92a64d15b98`
Grouped report: `Docs/researches/groups/group-003658-e92a64d15b98_research.md`

## `sources/bpf-next/fs/smb/client/cifsroot.c`
- Purpose: early-boot root filesystem support for mounting a CIFS root via `cifsroot=` kernel command line.
- Important symbols: `DEFAULT_MNT_OPTS`, `cifs_root_setup()`, `parse_srvaddr()`, `cifs_root_data()`, and the `__setup("cifsroot=", ...)` registration.
- Dependencies/config: uses boot/rootfs kernel facilities and `root_server_addr`; parsing is explicitly IPv4-only in current code.
- Integration role: converts kernel boot parameters into a root UNC path and mount options string for later rootfs mount handling.
- Risks/study notes: defaults still force `vers=1.0`, which is legacy/insecure relative to the rest of the client. Address parsing is intentionally minimal and strips only digits/dots, so hostname and IPv6 root mounts are not supported by this path.
