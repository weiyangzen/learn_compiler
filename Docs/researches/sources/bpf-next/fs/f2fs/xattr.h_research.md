# Research: sources/bpf-next/fs/f2fs/xattr.h

Source group: `group-003582-35c72a477bd7`
Grouped report: `Docs/researches/groups/group-003582-35c72a477bd7_research.md`

## `sources/bpf-next/fs/f2fs/xattr.h`
Purpose: defines the on-disk/in-memory xattr format, size/alignment macros, name indexes, and exported interfaces for F2FS xattr support.

Important symbols/configuration:
- On-disk constants: `F2FS_XATTR_MAGIC`, `F2FS_XATTR_INDEX_*`, `F2FS_XATTR_NAME_ENCRYPTION_CONTEXT`, `F2FS_XATTR_NAME_VERITY`.
- Layout structs: `struct f2fs_xattr_header`, `struct f2fs_xattr_entry`.
- ABI/layout macros: `XATTR_ALIGN`, `ENTRY_SIZE`, `XATTR_NEXT_ENTRY`, `IS_XATTR_LAST_ENTRY`, `VALID_XATTR_BLOCK_SIZE`, `MIN_OFFSET`, `MAX_VALUE_LEN`.
- Inline-xattr sizing: `MIN_INLINE_XATTR_SIZE`, `MAX_INLINE_XATTR_SIZE`, `DEFAULT_XATTR_SLAB_SIZE`.
- Config stubs: under `#ifdef CONFIG_F2FS_FS_XATTR`, real declarations; otherwise inline `-EOPNOTSUPP` fallbacks.

Dependencies/integration role:
- Shared contract for `xattr.c`, verity, encryption, ACL, and any code that needs to reason about xattr packing or reserved indexes.
- The macros encode the effective on-disk ABI for xattr parsing and must stay consistent with existing images.

Risks:
- Size/alignment macros are security-sensitive; mistakes here would corrupt attribute traversal.
- Index values are compatibility-sensitive, especially encryption and verity indexes.

Study notes:
- The block diagram at the bottom is the fastest way to understand F2FS xattr packing.
- `MIN_OFFSET()` and `MAX_VALUE_LEN()` are the key capacity formulas used by the writer.
