# Research: sources/bpf-next/include/linux/fscrypt.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fscrypt.h`
Purpose: primary filesystem encryption integration header, with full API under `CONFIG_FS_ENCRYPTION` and extensive no-op/error stubs otherwise.
Key symbols/config: `FSCRYPT_CONTENTS_ALIGNMENT`, `struct fscrypt_operations`, filename structs, inode info accessors with acquire ordering, dentry helpers, page/bounce-page helpers, policy/key/ioctl APIs, lookup/rename/link/setattr/symlink preparation helpers, and inline-crypto hooks under `CONFIG_FS_ENCRYPTION_INLINE_CRYPT`.
Dependencies/integration: attaches to `super_block->s_cop`, inode encryption info, dentry revalidation, bio/block-layer crypto, and mount-parameter parsing for dummy policies.
Risks/study notes: this header encodes many semantic gates based on `IS_ENCRYPTED()`, key availability, and config options; callers must not assume operations succeed just because the inode is encrypted. Several helpers rely on memory-ordering guarantees (`smp_load_acquire`, paired `cmpxchg_release`) and on correct dentry flag handling for no-key names.
