# Research: sources/bpf-next/fs/smb/client/link.c

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/link.c`
- Purpose: implements hardlink/symlink support, including Minshall+French pseudo-symlinks and SMB reparse/native symlink variants.
- Important symbols/config: `parse_mf_symlink()`, `format_mf_symlink()`, `check_mf_symlink()`, `create_mf_symlink()`, `cifs_hardlink()`, `cifs_symlink()`, plus SMB1/SMB2+ MF helpers (`cifs_query_mf_symlink()`, `smb3_query_mf_symlink()`, etc.). Symlink mode is selected via `cifs_symlink_type()`.
- Dependencies: crypto MD5 for MF checksum validation, protocol-specific open/read/write helpers, `server->ops->create/query_mf_symlink`, Unix extension helpers, and reparse helpers.
- Integration role: metadata code in `inode.c` and `readdir.c` can mark probable MF symlinks, while this file provides the expensive confirmation and creation logic. It also bridges mount policy to actual symlink encoding on the server.
- Risks/study notes: MF symlinks are regular files with a strict fixed-size format, so false positives/validation failures matter. The symlink creation switch mixes legacy Unix extensions, SFU emulation, MF symlinks, and native reparse points; study `cifs_symlink()` alongside `check_mf_symlink()`.
