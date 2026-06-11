# Research: sources/bpf-next/fs/smb/client/export.c

Source group: `group-003660-88ce5f94dec8`
Grouped report: `Docs/researches/groups/group-003660-88ce5f94dec8_research.md`

## `sources/bpf-next/fs/smb/client/export.c`
- Purpose: minimal NFS export support scaffolding for CIFS, guarded by `CONFIG_CIFS_NFSD_EXPORT`.
- Important symbols: `cifs_export_ops` only wires `generic_encode_ino32_fh` and a stub `cifs_get_parent()` that currently returns `-EACCES`.
- Dependencies: Linux exportfs interfaces and CIFS inode/debug headers.
- Integration role: this file declares intent to support exporting CIFS mounts via NFSD, but the visible implementation is incomplete and effectively nonfunctional without mandatory `fh_to_dentry` support.
- Risks: code comments explicitly note missing mandatory export operations and the reliance on stable server inode numbers (`serverino`). As shown, enabling the config does not provide a complete export implementation.
- Study notes: this file is mostly a placeholder; the comments are more informative than the code.
