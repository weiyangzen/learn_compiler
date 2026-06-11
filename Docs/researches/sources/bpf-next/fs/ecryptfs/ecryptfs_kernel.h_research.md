# Research: sources/bpf-next/fs/ecryptfs/ecryptfs_kernel.h

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/ecryptfs_kernel.h`
- Purpose: central ABI-like internal header defining constants, flags, private structs, inline lower-object accessors, and cross-file function prototypes for the filesystem.
- Important symbols/configuration: file/header constants (`MAGIC_ECRYPTFS_MARKER`, default cipher/key/IV sizes, packet tag constants), per-inode flags in `struct ecryptfs_crypt_stat`, mount-wide flags in `struct ecryptfs_mount_crypt_stat`, persistent cipher cache `struct ecryptfs_key_tfm`, message/daemon structs for userspace interaction, and numerous inline accessors mapping upper objects to lower objects.
- Dependencies: crypto MD5/skcipher headers, kernel key types, VFS types, `linux/ecryptfs.h` for userspace-visible structures/version constants.
- Integration role: this header defines the shared contract between all eCryptfs implementation files: VFS wrapping, crypto state, mount policy, keyring interaction, userspace daemon messaging, and xattr handling all meet here.
- Risks: many fixed-size buffers and flag bitfields require exact consistency with on-disk packet formats and userspace tools; changing struct semantics or constants here is highly compatibility-sensitive.
- Study notes: `ecryptfs_lower_header_size()` is a key helper for understanding upper/lower size translation. The header also shows feature gating around encrypted keys and optional messaging support.
