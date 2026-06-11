# Research: sources/bpf-next/fs/smb/client/reparse.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/reparse.c`
- Purpose: implements SMB reparse-point creation and parsing for three encodings visible here: native SMB symlinks, NFS-style reparse points, and WSL/LX reparse points.
- Important symbols: `create_reparse_symlink`, `create_native_symlink`, `detect_directory_symlink_target`, `mknod_nfs`, `mknod_wsl`, `parse_reparse_point`, `smb2_parse_native_symlink`, `cifs_reparse_point_to_fattr`.
- Dependencies: mount context and flags from `cifs_sb_info`/`smb3_fs_context`, server op table callbacks like `create_reparse_inode` and `open`, UTF-16 conversion helpers, SMB2 EA/reparse structs, tag constants from `smbfsctl.h`.
- Integration role: write path builds wire-format reparse buffers and optional WSL EAs before `ops->create_reparse_inode`; read path decodes returned reparse buffers into `cifs_open_info_data` and later into `cifs_fattr`.
- Risks: absolute symlink translation is policy-heavy and brittle (`symlinkroot`, POSIX-vs-NT path handling, `\??\` masking); directory/file symlink detection can silently fall back to “file symlink”; multiple length/offset calculations make malformed-buffer handling security-relevant.
- Study notes: follow the three formats separately. Native symlinks care most about path conversion and `SYMLINK_FLAG_RELATIVE`; NFS maps Linux inode kinds through `InodeType`; WSL uses both reparse tags and `$LX*` EAs to reconstruct mode/uid/gid/dev.
