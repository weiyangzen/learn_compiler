## `sources/bpf-next/fs/ecryptfs/crypto.c`
- Purpose: core data-path and metadata crypto for eCryptfs. It initializes per-inode crypto state, derives IVs, encrypts/decrypts page extents, serializes/deserializes header metadata, and handles filename encode/decode glue around tag-70 packets.
- Important symbols/configuration: `ecryptfs_crypt_stat` lifecycle (`ecryptfs_init_crypt_stat`, `ecryptfs_destroy_crypt_stat`), `ecryptfs_init_crypt_ctx()` using `cbc(<cipher>)`, IV derivation via `ecryptfs_derive_iv()` and `ecryptfs_compute_root_iv()`, page crypto via `crypt_extent()`/`ecryptfs_encrypt_page()`/`ecryptfs_decrypt_page()`, header parsing/writing via `ecryptfs_write_headers_virt()` and `ecryptfs_read_headers_virt()`, mount-to-inode propagation via `ecryptfs_copy_mount_wide_*`, filename transport encoding via `ecryptfs_encode_for_filename()` and `ecryptfs_decode_from_filename()`.
- Dependencies: Linux skcipher API, MD5 helpers, page/folio APIs, xattr VFS helpers, key references, and packet helpers declared in `ecryptfs_kernel.h` such as `ecryptfs_generate_key_packet_set()`, `ecryptfs_parse_packet_set()`, `ecryptfs_write_tag_70_packet()`, and lower I/O helpers.
- Integration role: this file is the bridge between VFS file operations and the crypto/key packet layer. `inode.c`/`file.c` trigger metadata setup and reads; keystore code provides packet formats and key resolution; lower-file reads/writes are routed through helpers declared in the shared header.
- Risks: extensive use of MD5 for IV/root-IV derivation is legacy and security-sensitive; filename reverse map silently maps many invalid bytes to `0`; several paths depend on mount flags being coherent (`ECRYPTFS_METADATA_IN_XATTR`, filename encryption flags); `virt_to_scatterlist()` returns `-ENOMEM` for insufficient SG slots, so callers rely on small object layouts; verbosity mode logs key material.
- Study notes: header format is explicitly documented in comments near `ecryptfs_write_headers_virt()`. The file-format compatibility path is version-aware (`file_version >= 1` gets parsed metadata, older versions fall back to defaults). Filename encryption support in this file is effectively FNEK-only on encode/decode paths.

## `sources/bpf-next/fs/ecryptfs/debug.c`
- Purpose: debug-only dumping helpers for auth tokens and raw buffers.
- Important symbols/configuration: `ecryptfs_dump_auth_tok()` prints token type, salt, signature, session-key flags, and optionally decrypted/encrypted key bytes; `ecryptfs_dump_hex()` gates hex dumps on `ecryptfs_verbosity >= 1`.
- Dependencies: `ecryptfs_auth_tok` layout and constants from `ecryptfs_kernel.h`, `print_hex_dump()`, and `ecryptfs_to_hex()`.
- Integration role: used by crypto/keystore paths when verbose logging is enabled, especially around session-key generation and decryption.
- Risks: explicitly leaks highly sensitive key material to kernel logs when verbosity is enabled.
- Study notes: this file is operationally small but important for understanding why `main.c` warns that secret values can enter syslog.

## `sources/bpf-next/fs/ecryptfs/dentry.c`
- Purpose: eCryptfs dentry operations layer, mainly cache revalidation and lower-dentry lifetime handling.
- Important symbols/configuration: `ecryptfs_d_revalidate()` forwards revalidation to the lower dentry when it supports `DCACHE_OP_REVALIDATE`, rejects RCU lookup with `-ECHILD`, and refreshes upper inode attributes from the lower inode; `ecryptfs_d_release()` drops the lower dentry stored in `d_fsdata`; exported ops table is `ecryptfs_dops`.
- Dependencies: VFS dcache/name snapshot helpers, `fsstack_copy_attr_all()`, and inline lower-object accessors from `ecryptfs_kernel.h`.
- Integration role: installed as the default dentry ops in `main.c` so every eCryptfs dentry carries and manages its lower dentry reference.
- Risks: correctness depends on `d_fsdata` always containing a valid lower dentry reference; positive dentries with zero link count are invalidated aggressively.
- Study notes: `d_fsdata` is not opaque here; the entire stack depends on it being the lower dentry, which is set by helpers in the shared header and by lookup/interpose code in `inode.c`.

## `sources/bpf-next/fs/ecryptfs/ecryptfs_kernel.h`
- Purpose: central ABI-like internal header defining constants, flags, private structs, inline lower-object accessors, and cross-file function prototypes for the filesystem.
- Important symbols/configuration: file/header constants (`MAGIC_ECRYPTFS_MARKER`, default cipher/key/IV sizes, packet tag constants), per-inode flags in `struct ecryptfs_crypt_stat`, mount-wide flags in `struct ecryptfs_mount_crypt_stat`, persistent cipher cache `struct ecryptfs_key_tfm`, message/daemon structs for userspace interaction, and numerous inline accessors mapping upper objects to lower objects.
- Dependencies: crypto MD5/skcipher headers, kernel key types, VFS types, `linux/ecryptfs.h` for userspace-visible structures/version constants.
- Integration role: this header defines the shared contract between all eCryptfs implementation files: VFS wrapping, crypto state, mount policy, keyring interaction, userspace daemon messaging, and xattr handling all meet here.
- Risks: many fixed-size buffers and flag bitfields require exact consistency with on-disk packet formats and userspace tools; changing struct semantics or constants here is highly compatibility-sensitive.
- Study notes: `ecryptfs_lower_header_size()` is a key helper for understanding upper/lower size translation. The header also shows feature gating around encrypted keys and optional messaging support.

## `sources/bpf-next/fs/ecryptfs/file.c`
- Purpose: file and directory `file_operations` for the eCryptfs upper layer.
- Important symbols/configuration: read wrappers `ecryptfs_read_update_atime()` and `ecryptfs_splice_read_update_atime()`, directory decode path `ecryptfs_filldir()`/`ecryptfs_readdir()`, metadata bootstrapping in `read_or_initialize_metadata()`, main open path `ecryptfs_open()`, directory open path `ecryptfs_dir_open()`, and exported ops tables `ecryptfs_main_fops` / `ecryptfs_dir_fops`.
- Dependencies: generic VFS read/write/splice helpers, lower-file reference helpers (`ecryptfs_get_lower_file()` / `ecryptfs_put_lower_file()`), filename decode helper, and mount/inode crypto state from the shared header.
- Integration role: this is the entry point for normal userspace file IO. It ensures the lower file is open, metadata is read or initialized, upper atime changes are mirrored down, and encrypted filenames are decoded during directory iteration.
- Risks: plaintext passthrough mode masks metadata-read failures and clears encrypted-state flags, so behavior changes substantially by mount option; open-time policy application is currently hardwired to set `ECRYPTFS_POLICY_APPLIED | ECRYPTFS_ENCRYPTED`; lower RO files reject upper writable opens.
- Study notes: `ecryptfs_filldir()` intentionally hides `-EINVAL` decode failures to tolerate plaintext lower dentries like `lost+found` under filename-encrypted mounts.

## `sources/bpf-next/fs/ecryptfs/inode.c`
- Purpose: inode operations, lookup/interpose logic, create/remove/rename plumbing, upper/lower size translation, setattr/truncate handling, symlink translation, xattr passthrough, and ACL/fileattr forwarding.
- Important symbols/configuration: inode cache matching via `ecryptfs_inode_test()`/`ecryptfs_inode_set()`, interposition via `ecryptfs_interpose()` and `ecryptfs_lookup_interpose()`, create/init via `ecryptfs_do_create()` and `ecryptfs_initialize_file()`, size translation via `upper_size_to_lower_size()`, truncation in `__ecryptfs_truncate()`, filename-encrypted lookup in `ecryptfs_lookup()`, and exported inode ops tables for regular files, directories, and symlinks.
- Dependencies: lower VFS mutation helpers (`vfs_create`, `vfs_unlink`, `vfs_rename`, etc.), shared crypto metadata helpers, lower-file open helpers, xattr/ACL/fileattr VFS APIs, and address-space ops symbol `ecryptfs_aops`.
- Integration role: this file is the main VFS wrapping layer. It maps upper dentries/inodes onto lower objects, makes upper metadata mimic lower metadata, and invokes crypto initialization and metadata parsing at creation and lookup time.
- Risks: truncation logic is subtle because upper and lower sizes differ by headers/extents; metadata-read failures are sometimes intentionally downgraded to allow plaintext passthrough; encrypted filename lookup depends on correct mount-wide filename settings; casefolded lower directories are rejected outright.
- Study notes: regular-file lookup explicitly reads header/xattr metadata early through `ecryptfs_i_size_read()` so upper inode size can reflect decrypted size before normal IO begins.

## `sources/bpf-next/fs/ecryptfs/keystore.c`
- Purpose: packet-format parsing/writing and key-management logic for FEKs/FNEKs and auth tokens, including interaction with kernel keyrings and optional userspace daemon requests.
- Important symbols/configuration: packet length codecs (`ecryptfs_parse_packet_length`, `ecryptfs_write_packet_length`), tag handlers for RFC2440-inspired packets (`parse/write_tag_1/3/11/64/66`, `parse_tag_65/67`, `write/parse_tag_70`), auth-token lookup/validation helpers, session-key decrypt/encrypt paths for passphrase and public-key tokens, and packet-set orchestration in `ecryptfs_parse_packet_set()` / `ecryptfs_generate_key_packet_set()`.
- Dependencies: kernel key APIs, encrypted/user key payload accessors from the shared header, skcipher API, MD5, messaging hooks (`ecryptfs_send_message`, `ecryptfs_wait_for_response`) when PKI flows require userspace, and crypto context cache helpers.
- Integration role: this is the serialization and key-resolution layer underneath `crypto.c`. Header metadata embeds packet sets from here; metadata reads parse those packets here to recover FEKs; filename encryption uses tag-70 helpers from here.
- Risks: security and compatibility are tightly bound to legacy RFC2440-style formats and MD5-based derivations; several routines handle sensitive material and only partially zero/free buffers; packet parsing is boundary-sensitive and returns generic `-EIO`/`-EINVAL` on many malformed cases; passphrase path assumes S2K ID 3 and MD5 only.
- Study notes: `ecryptfs_parse_packet_set()` is the key control-flow function for file open/read: it parses header packets, searches available auth tokens, tries candidates until one decrypts the FEK, then computes the root IV and initializes the file cipher context.

## `sources/bpf-next/fs/ecryptfs/kthread.c`
- Purpose: dedicated kernel thread that retries lower-file opens with elevated/opening-context behavior when direct open fails for writable access.
- Important symbols/configuration: request struct `ecryptfs_open_req`, global controller `ecryptfs_kthread_ctl`, worker loop `ecryptfs_threadfn()`, lifecycle `ecryptfs_init_kthread()` / `ecryptfs_destroy_kthread()`, and public API `ecryptfs_privileged_open()`.
- Dependencies: kernel thread, freezer, waitqueue, completion, and lower `dentry_open()` semantics.
- Integration role: used by `main.c` lower-file initialization; it provides the fallback path that lets eCryptfs maintain a shared lower file with RW access when a normal open using current creds is insufficient.
- Risks: shutdown races are handled manually with a zombie flag and request completion; this is infrastructure-heavy for a single fallback behavior, so ordering with module teardown matters.
- Study notes: direct `dentry_open()` is attempted first in `ecryptfs_privileged_open()`. The thread path is only used when RW open fails and the lower inode is not read-only.

## `sources/bpf-next/fs/ecryptfs/main.c`
- Purpose: module entry/exit, filesystem registration, mount option parsing/validation, superblock setup, sysfs exposure, lower-file reference management, and slab-cache initialization.
- Important symbols/configuration: module params `ecryptfs_verbosity`, `ecryptfs_message_buf_len`, `ecryptfs_message_wait_timeout`, `ecryptfs_number_of_users`; lower-file refcount API `ecryptfs_get_lower_file()` / `ecryptfs_put_lower_file()`; mount-option parser `ecryptfs_parse_param()` over `ecryptfs_fs_param_spec`; validation in `ecryptfs_validate_options()`; superblock creation in `ecryptfs_get_tree()`; caches described by `ecryptfs_cache_infos`; module init/exit in `ecryptfs_init()` / `ecryptfs_exit()`.
- Dependencies: fs_context API, VFS superblock helpers, sysfs, kernel module framework, lower-path lookup, crypto cache helpers, kthread/messaging/crypto init routines, and many structs/prototypes from `ecryptfs_kernel.h`.
- Integration role: this is the top-level orchestrator. It converts mount options into `mount_crypt_stat`, validates keys/ciphers, wires dentry/xattr/super ops, allocates slab caches, initializes subsystem helpers, and registers the `ecryptfs` filesystem type.
- Risks: mount-time behavior depends on many interrelated options (`sig`, cipher, xattr metadata, encrypted view, filename encryption); FIPS mode hard-disables the filesystem; recursion/idmapped mounts/casefolded lower dirs are rejected by code in this and related files; verbosity can log secrets.
- Study notes: `ecryptfs_get_tree()` enforces read-only mounts for encrypted-view mode and lower read-only mounts. The cache table is a useful index of all core private object types used across the subsystem.

## `sources/bpf-next/fs/ecryptfs/messaging.c`
- Purpose: kernel-side request/response transport state for communicating with `ecryptfsd` via per-user daemons and message-context pools.
- Important symbols/configuration: free/alloc lists of `ecryptfs_msg_ctx`, daemon hash keyed by effective UID, sequence counter `ecryptfs_msg_counter`, daemon lifecycle (`ecryptfs_spawn_daemon`, `ecryptfs_exorcise_daemon`), request send path (`ecryptfs_send_message_locked`, `ecryptfs_send_message`), response delivery (`ecryptfs_process_response`), waiter path (`ecryptfs_wait_for_response`), and subsystem lifecycle (`ecryptfs_init_messaging`, `ecryptfs_release_messaging`).
- Dependencies: list/hashlist primitives, mutexes, task wakeups, timeout scheduling, miscdev hooks declared in the shared header, and user namespace helpers for hashing current euid.
- Integration role: keystore PKI flows use this subsystem to ask userspace to encrypt/decrypt FEKs. It multiplexes outstanding requests through bounded message contexts and dispatches by effective user daemon.
- Risks: bounded context pool can exhaust under load; timeouts are interruptible and return `-ENOMSG`; daemon teardown drops queued messages; correctness depends on sequence/index validation and disciplined lock ordering across daemon and msg_ctx structures.
- Study notes: the design is intentionally per-user, not global. `ecryptfs_find_daemon_by_euid()` makes current effective UID the routing key, which matters for mounts and requests issued under different credentials.
