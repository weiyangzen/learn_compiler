# Research: sources/bpf-next/fs/smb/common/md4.h

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/common/md4.h`
- Purpose: public header for the common MD4 implementation.
- Important symbols/configuration: digest/block/hash size constants; `struct md4_ctx` with `hash`, `block`, and `byte_count`; prototypes for `cifs_md4_init`, `cifs_md4_update`, `cifs_md4_final`.
- Dependencies: `linux/types.h`.
- Integration role: shared API contract between `cifs_md4.c` and its consumers in SMB code.
- Risks: the header comment incorrectly says “Common values for ARC4 Cipher Algorithm”, which is a documentation bug and easy source of confusion when navigating the codebase.
- Study notes: `md4_ctx` stores a full 64-byte work block as 16 `u32`s, matching the implementation’s transform logic.
