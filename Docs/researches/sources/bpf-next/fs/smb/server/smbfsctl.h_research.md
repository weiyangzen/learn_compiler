# Research: sources/bpf-next/fs/smb/server/smbfsctl.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/smbfsctl.h`
- Purpose: constant definitions for SMB/CIFS FSCTL/ioctl operation codes and a few reparse tags.
- Important symbols/configuration: operation numbers for referrals, oplock requests, copychunk, sparse/zero-data, negotiate validation, network-interface queries, and pipe operations; WSL-specific reparse tags like `IO_REPARSE_TAG_LX_SYMLINK_LE`.
- Dependencies: no code dependencies beyond endian helpers used in the `_LE` tag constants.
- Integration role: shared numeric ABI surface for FSCTL request decoding/encoding elsewhere in ksmbd.
- Risks: header is declarative only; correctness depends entirely on these values matching protocol specs.
- Study notes: use as an opcode lookup table when tracing FSCTL handling in other files.
