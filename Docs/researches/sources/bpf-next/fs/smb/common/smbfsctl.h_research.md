# Research: sources/bpf-next/fs/smb/common/smbfsctl.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/common/smbfsctl.h`
- Purpose: defines SMB/CIFS FSCTL/IOCTL codes and reparse-tag constants that map to Windows FSCC/SMB2 protocol operations.
- Important symbols: bit masks for FSCTL layout, many `FSCTL_*` operation codes, `IO_REPARSE_TAG_*` constants, `IS_REPARSE_TAG_NAME_SURROGATE(tag)`, and `SMB2_0_IOCTL_IS_FSCTL`.
- Dependencies: pure macro header; depends on callers understanding Windows FSCTL encoding.
- Integration role: shared protocol constants for server/client request dispatch, reparse-point handling, copy offload, oplocks, integrity operations, named pipes, snapshots, and network interface queries.
- Risks: many comments say “BB add struct”, meaning codes exist before payload structures are defined locally; misuse of these codes without matching buffer layouts would break interoperability. Numeric correctness matters because these are wire-visible control codes.
- Study notes: the header groups codes by device/access/function/method composition, which helps derive or verify unknown constants; the reparse tag list includes Windows, DFS, NFS, Azure File Sync, AF_UNIX, and WSL tags.
