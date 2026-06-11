# Research: sources/bpf-next/fs/hpfs/ea.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/ea.c`
- Purpose: read, write, create, and remove HPFS extended attributes stored inline in fnodes or externally in sectors/anodes.
- Important symbols: `hpfs_ea_ext_remove()`, `hpfs_read_ea()`, `hpfs_get_ea()`, `hpfs_set_ea()`, plus helpers for indirect EA values.
- Dependencies: EA sector/tree I/O from `anode.c`, sector allocation from `alloc.c`, and EA layout helpers from `hpfs_fn.h`.
- Integration role: supplies the metadata mechanism used elsewhere for UID/GID/MODE/DEV and symlink payloads.
- Risks/study notes: `hpfs_set_ea()` only updates existing attributes if the value size matches exactly; resizing is effectively unsupported. The comment explicitly says some paths are rarely used and not well trusted, especially migration from inline to external EA storage and anode-based EA expansion.
