# Research: sources/bpf-next/fs/ecryptfs/crypto.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/crypto.c`
- Purpose: core data-path and metadata crypto for eCryptfs. It initializes per-inode crypto state, derives IVs, encrypts/decrypts page extents, serializes/deserializes header metadata, and handles filename encode/decode glue around tag-70 packets.
- Important symbols/configuration: `ecryptfs_crypt_stat` lifecycle (`ecryptfs_init_crypt_stat`, `ecryptfs_destroy_crypt_stat`), `ecryptfs_init_crypt_ctx()` using `cbc(<cipher>)`, IV derivation via `ecryptfs_derive_iv()` and `ecryptfs_compute_root_iv()`, page crypto via `crypt_extent()`/`ecryptfs_encrypt_page()`/`ecryptfs_decrypt_page()`, header parsing/writing via `ecryptfs_write_headers_virt()` and `ecryptfs_read_headers_virt()`, mount-to-inode propagation via `ecryptfs_copy_mount_wide_*`, filename transport encoding via `ecryptfs_encode_for_filename()` and `ecryptfs_decode_from_filename()`.
- Dependencies: Linux skcipher API, MD5 helpers, page/folio APIs, xattr VFS helpers, key references, and packet helpers declared in `ecryptfs_kernel.h` such as `ecryptfs_generate_key_packet_set()`, `ecryptfs_parse_packet_set()`, `ecryptfs_write_tag_70_packet()`, and lower I/O helpers.
- Integration role: this file is the bridge between VFS file operations and the crypto/key packet layer. `inode.c`/`file.c` trigger metadata setup and reads; keystore code provides packet formats and key resolution; lower-file reads/writes are routed through helpers declared in the shared header.
- Risks: extensive use of MD5 for IV/root-IV derivation is legacy and security-sensitive; filename reverse map silently maps many invalid bytes to `0`; several paths depend on mount flags being coherent (`ECRYPTFS_METADATA_IN_XATTR`, filename encryption flags); `virt_to_scatterlist()` returns `-ENOMEM` for insufficient SG slots, so callers rely on small object layouts; verbosity mode logs key material.
- Study notes: header format is explicitly documented in comments near `ecryptfs_write_headers_virt()`. The file-format compatibility path is version-aware (`file_version >= 1` gets parsed metadata, older versions fall back to defaults). Filename encryption support in this file is effectively FNEK-only on encode/decode paths.
