## `sources/bpf-next/net/can/j1939/transport.c`
- Purpose: implements J1939 transport protocol sessioning for simple frames, TP, and ETP, including transmit/receive state machines, packet segmentation/reassembly, abort handling, and session lifecycle on top of CAN sk_buffs.
- Important symbols and deps: TP/ETP PGN and command constants, `enum j1939_xtp_abort`, module-tunable globals `j1939_tp_block`, `j1939_tp_packet_delay`, `j1939_tp_padding`; core entry points are `j1939_tp_send()`, `j1939_tp_recv()`, `j1939_simple_recv()`, `j1939_cancel_active_session()`, `j1939_tp_init()`. It depends heavily on `j1939_priv`, `j1939_session`, socket errqueue helpers, address-claim fixups, CAN skb extensions, and hrtimers.
- Integration, risks, study notes: active sessions are tracked under `active_session_list_lock` with kref ownership and timer-held refs, so timer cancel/deactivate ordering is critical; `j1939_tp_txtimer()` and `j1939_tp_rxtimer()` are the main async drivers. Study the flow as `send/new session -> RTS/BAM -> CTS/DPO/DAT/EOMA -> completion/abort`, and watch for edge cases around broadcast TP, retransmit exhaustion, duplicate CTS/data, PGN mismatches, and refcount drops in error paths.

## `sources/bpf-next/net/can/proc.c`
- Purpose: exposes PF_CAN core runtime state via `/proc/net/can`, including packet statistics and receive-list dumps for global/device-specific filter tables.
- Important symbols and deps: proc entry names like `stats`, `reset_stats`, `rcvlist_*`; `can_stat_update()` updates rolling rates and ratios once per second, while `can_rcvlist_*_proc_show()` traverse RCU-protected receiver lists. Depends on `struct net->can`, `receiver`, CAN core receive-list stats, procfs `seq_file`, and netdevice iteration.
- Integration, risks, study notes: `user_reset` is a file-global flag, so reset requests are not obviously per-netns from this file alone; stats logic guards against jiffies and counter overflow by reinitializing. Useful entry points for understanding CAN core fanout are `can_print_rcvlist()` and `can_init_proc()/can_remove_proc()`.

## `sources/bpf-next/net/can/raw.c`
- Purpose: implements `CAN_RAW` sockets for PF_CAN, including bind/filter registration, send/receive paths, sockopts, CAN FD/XL handling, and device notifier reactions.
- Important symbols and deps: `struct raw_sock` stores bind state, filters, error mask, CAN XL VCID options, and per-CPU dedup state; hot-path functions are `raw_rcv()`, `raw_sendmsg()`, `raw_recvmsg()`, `raw_setsockopt()`, `raw_bind()`. It integrates with CAN core via `can_rx_register()`, `can_send()`, skb CAN extension helpers, and netdevice notifier callbacks.
- Integration, risks, study notes: receive dedup for multi-filter matches relies on per-CPU `uniqframe` state and optional `join_filters`; bind/filter updates re-register handlers under RTNL+socket lock; CAN XL support includes VCID filtering/rewriting. Study the option matrix (`CAN_RAW_FILTER`, `ERR_FILTER`, loopback, own-msgs, FD/XL, VCID, join-filters) and the unregister path in `raw_notify()`/`raw_release()` for lifetime correctness.

## `sources/bpf-next/net/ceph/Kconfig`
- Purpose: declares build-time configuration for the Ceph networking/core library used by CephFS and RBD.
- Important symbols and deps: `CEPH_LIB` pulls in networking, crypto, key management, and DNS-related dependencies; `CEPH_LIB_PRETTYDEBUG` adds file:line debug output; `CEPH_LIB_USE_DNS_RESOLVER` enables monitor hostname resolution through `DNS_RESOLVER`.
- Integration, risks, study notes: this file is the feature gate for everything built into `libceph.o`; notable runtime behavior changes include debug overhead and optional in-kernel DNS resolution.

## `sources/bpf-next/net/ceph/Makefile`
- Purpose: assembles `libceph.o` from the Ceph common library, messenger, auth, crypto, CRUSH, OSD/monitor, and utility objects.
- Important symbols and deps: `obj-$(CONFIG_CEPH_LIB) += libceph.o`; `libceph-y` shows the link composition and major subsystem boundaries such as `messenger_v1/v2`, `auth_*`, `osd_client/osdmap`, and `crush/*`.
- Integration, risks, study notes: this is the authoritative map of what the Ceph core library contains in this subset; it is useful for understanding which source files participate in the module ABI and init/exit sequencing.

## `sources/bpf-next/net/ceph/armor.c`
- Purpose: provides Ceph’s simple PEM-style base64 armor/unarmor helpers for secret material and encoded keys.
- Important symbols and deps: `ceph_armor()` encodes with 64-character line wrapping and `=` padding; `ceph_unarmor()` decodes via `decode_bits()` and only explicitly skips newline characters.
- Integration, risks, study notes: used by key parsing in `crypto.c`; decoder rejects invalid characters and truncated quartets, but visible code only tolerates `\n` as whitespace, not broader PEM formatting. Check callers for buffer sizing because these routines do not allocate.

## `sources/bpf-next/net/ceph/auth.c`
- Purpose: generic Ceph auth framework that negotiates auth protocol, dispatches protocol-specific ops, builds monitor/service auth messages, and manages authorizers for msgr1/msgr2 flows.
- Important symbols and deps: protocol selection via `supported_protocols[]`, `init_protocol()`, and `ceph_auth_client_ops`; key entry points are `ceph_auth_init()`, `ceph_handle_auth_reply()`, `ceph_build_auth()`, `__ceph_auth_get_authorizer()`, and the msgr2 helpers `ceph_auth_get_request()`/`ceph_auth_handle_*`. Depends on `auth_none` and `auth_x` backends plus Ceph encode/decode helpers.
- Integration, risks, study notes: all mutable auth-client state is serialized by `ac->mutex`; protocol switches destroy prior backend state, and many paths assume backend ops are present and correct. Study this file as the backend-neutral control plane, then map its callbacks to `auth_none.c` and `auth_x.c`.

## `sources/bpf-next/net/ceph/auth_none.c`
- Purpose: implements the trivial “none” auth protocol, mainly carrying entity name and global id without cryptographic challenge/response.
- Important symbols and deps: backend ops are `reset`, `is_authenticated`, `should_authenticate`, `build_request`, `handle_reply`, and `ceph_auth_none_create_authorizer()`; per-client state is just `struct ceph_auth_none_info { bool starting; }`.
- Integration, risks, study notes: this backend mostly flips `starting` false after the first reply and emits a fixed authorizer blob; the small state surface makes it a good reference backend for understanding the `ceph_auth_client_ops` contract.

## `sources/bpf-next/net/ceph/auth_none.h`
- Purpose: declares the null-auth private structures and initializer.
- Important symbols and deps: `struct ceph_none_authorizer` embeds `struct ceph_authorizer` plus a fixed `buf[128]`; `struct ceph_auth_none_info` carries the `starting` flag; exports `ceph_auth_none_init()`.
- Integration, risks, study notes: the fixed authorizer buffer size is part of the backend’s visible wire-build constraint; changes here affect both backend allocation and auth framework expectations.

## `sources/bpf-next/net/ceph/auth_x.c`
- Purpose: implements CephX authentication/authorization, including ticket acquisition and renewal, authorizer construction, encrypted challenge/reply exchange, service-ticket caching, and message signing.
- Important symbols and deps: central state is `struct ceph_x_info` with secret key, rb-tree of `ceph_x_ticket_handler`, and cached auth authorizer; key flows are `ceph_x_build_request()`, `ceph_x_handle_reply()`, `process_one_ticket()`, `ceph_x_build_authorizer()`, `ceph_x_verify_authorizer_reply()`, and `ceph_x_sign_message()`. It depends on `crypto.c`, `auth_x_protocol.h`, Ceph buffer management, and messenger feature bits.
- Integration, risks, study notes: this file is wire-format and lifetime heavy: ticket validity uses `renew_after`/`expires`, secrets are decrypted into mutable buffers and sometimes zeroed, and usage-slot indexing must match prepared crypto transforms. Study in stages: ticket cache model, auth monitor handshake, service authorizer handshake, then message-signature logic.

## `sources/bpf-next/net/ceph/auth_x.h`
- Purpose: declares CephX private types used by the backend.
- Important symbols and deps: `ceph_x_ticket_handler` stores per-service session key, ticket blob, and renewal metadata; `ceph_x_authorizer` stores the service authorizer buffer and encrypted scratch buffer `CEPHX_AU_ENC_BUF_LEN`; `ceph_x_info` holds the client secret, server challenge, key bitmap, and ticket rb-tree.
- Integration, risks, study notes: these layouts explain the ownership and cache model used in `auth_x.c`; the fixed encrypted buffer size is security-sensitive because it must accommodate multiple encrypted protocol variants.

## `sources/bpf-next/net/ceph/auth_x_protocol.h`
- Purpose: defines CephX wire protocol constants and packed request/reply structures shared by the CephX implementation.
- Important symbols and deps: opcodes like `CEPHX_GET_AUTH_SESSION_KEY`, key-usage constants for different encrypted blobs, and packed structs such as `ceph_x_ticket_blob`, `ceph_x_authenticate`, `ceph_x_authorize_a/b`, and `ceph_x_encrypt_header`.
- Integration, risks, study notes: this is ABI-critical wire-format source; structure packing, field order, and usage IDs must stay aligned with both crypto slots and encode/decode code in `auth_x.c`.

## `sources/bpf-next/net/ceph/buffer.c`
- Purpose: implements refcounted heap/kvmalloc-backed `ceph_buffer` allocation and decode support.
- Important symbols and deps: `ceph_buffer_new()` allocates the header plus `kvmalloc` data region, `ceph_buffer_release()` frees via `kvfree`, and `ceph_decode_buffer()` decodes length-prefixed buffers from Ceph wire data.
- Integration, risks, study notes: this utility underpins ticket blobs and other variable-length payloads; callers must obey kref ownership and treat decoded lengths as untrusted until `ceph_decode_need()` passes.

## `sources/bpf-next/net/ceph/ceph_common.c`
- Purpose: provides the main libceph client/common glue: module init/exit, option parsing and printing, client creation/destruction, fsid checks, and monitor/OSD session establishment.
- Important symbols and deps: feature exposure via `supported_features` module param; option handling through `ceph_alloc_options()`, `ceph_parse_param()`, `ceph_compare_options()`, `ceph_print_client_options()`; client lifecycle through `ceph_create_client()`, `ceph_destroy_client()`, `ceph_open_session()`, `ceph_wait_for_latest_osdmap()`. Depends on messenger, mon client, osd client, crypto, keyrings, fs_parser, debugfs, and mount-time wait queues.
- Integration, risks, study notes: this is the entry point tying config/state to the lower subsystems. Watch for option-comparison subtleties, mount-time timeout behavior in `__ceph_open_session()`, and how message-signing options alter required feature bits.

## `sources/bpf-next/net/ceph/ceph_hash.c`
- Purpose: exposes Ceph string hash implementations used by higher-level placement/naming logic.
- Important symbols and deps: `ceph_str_hash_rjenkins()`, `ceph_str_hash_linux()`, dispatcher `ceph_str_hash()`, and `ceph_str_hash_name()`.
- Integration, risks, study notes: default/unknown hash type returns `-1` through an unsigned return type, which callers must treat carefully; otherwise this is straightforward utility code.

## `sources/bpf-next/net/ceph/ceph_strings.c`
- Purpose: provides string name helpers for entity types, auth protocols, connection modes, OSD ops, watch ops, and OSD states.
- Important symbols and deps: `ceph_entity_type_name()`, `ceph_auth_proto_name()`, `ceph_con_mode_name()`, `ceph_osd_op_name()`, `ceph_osd_watch_op_name()`, `ceph_osd_state_name()`.
- Integration, risks, study notes: primarily logging/debug support; `ceph_osd_op_name()` depends on the macro-expanded OSD op list, so it tracks protocol enums indirectly.

## `sources/bpf-next/net/ceph/cls_lock_client.c`
- Purpose: implements client-side encoding/decoding for Ceph OSD class `lock` operations such as lock, unlock, break-lock, set-cookie, assert-locked, and get-info.
- Important symbols and deps: request builders `ceph_cls_lock()`, `ceph_cls_unlock()`, `ceph_cls_break_lock()`, `ceph_cls_set_cookie()`, `ceph_cls_assert_locked()`, plus decode helpers `decode_locker()` and `decode_lockers()`. Depends on `ceph_osdc_call()`, OSD request helpers, Ceph encoding macros, and page-backed request buffers.
- Integration, risks, study notes: every operation manually computes encoded buffer size and rejects over-`PAGE_SIZE` requests; returned locker/tag memory ownership is explicit and easy to leak. Good study path: compare buffer-size math with the exact encode sequence for each operation.

## `sources/bpf-next/net/ceph/crush/crush.c`
- Purpose: provides CRUSH map/bucket teardown and generic bucket weight accessors.
- Important symbols and deps: `crush_get_bucket_item_weight()` switches on bucket algorithm, while `crush_destroy_*()` and `crush_destroy()` free bucket/rule/name/choose-arg allocations depending on kernel/non-kernel build.
- Integration, risks, study notes: this is lifecycle support for CRUSH maps consumed by the mapper; unknown bucket algorithms silently yield weight `0` or skip destroy logic, so enum drift would be dangerous.

## `sources/bpf-next/net/ceph/crush/crush_ln_table.h`
- Purpose: holds precomputed lookup tables used by CRUSH straw2 logarithm approximation in the mapper.
- Important symbols and deps: `__RH_LH_tbl` and `__LL_tbl` encode fixed-point reciprocals/log2 values consumed by `crush_ln()` in `mapper.c`.
- Integration, risks, study notes: these tables are ABI/data-format relevant for deterministic placement behavior; despite table-like usage they are declared as writable `static __s64`, not `const`, so accidental mutation would be catastrophic.

## `sources/bpf-next/net/ceph/crush/hash.c`
- Purpose: implements CRUSH’s Jenkins-based 32-bit hash variants over 1..5 inputs plus a name helper.
- Important symbols and deps: `crush_hash32[_2.._5]()` dispatch on `CRUSH_HASH_RJENKINS1`; internal helpers compose repeated `crush_hashmix` rounds.
- Integration, risks, study notes: these hashes feed bucket selection and out-weight tests in `mapper.c`; unknown hash types return `0`, which would collapse placement randomness if misconfigured.

## `sources/bpf-next/net/ceph/crush/mapper.c`
- Purpose: implements the core CRUSH placement engine, including bucket-specific choose algorithms, retry/collision handling, workspace setup, and CRUSH rule interpretation.
- Important symbols and deps: bucket choosers (`bucket_*_choose`), fixed-point `crush_ln()` for straw2, recursive selectors `crush_choose_firstn()` and `crush_choose_indep()`, workspace initializer `crush_init_workspace()`, and top-level `crush_do_rule()`. It depends on CRUSH map/rule/bucket metadata, hash helpers, and the lookup tables from `crush_ln_table.h`.
- Integration, risks, study notes: this file is the placement-critical algorithmic core; correctness depends on negative bucket IDs indexing `map->buckets` and `choose_args`, retry counters matching rule semantics, and workspace layout matching `map->working_size`. Study `crush_do_rule()` as an interpreter over rule steps, then drill into firstn vs indep and the straw2 chooser.

## `sources/bpf-next/net/ceph/crypto.c`
- Purpose: implements Ceph key parsing, transform preparation, symmetric encryption/decryption, HMAC support, scatter-gather setup for kvmalloc/vmalloc buffers, and the kernel key type `ceph`.
- Important symbols and deps: key lifecycle via `ceph_crypto_key_prepare()/clone()/decode()/unarmor()/destroy()`, crypto operations via `ceph_crypt()`, `ceph_crypt_data_offset()`, `ceph_crypt_buflen()`, and `ceph_hmac_sha256()`, plus keyring hooks `ceph_key_preparse()` and `key_type_ceph`. Depends on kernel crypto APIs for AES-CBC and Kerberos AES256, Ceph armor/decode helpers, and key management.
- Integration, risks, study notes: security-sensitive areas include padding validation, explicit zeroization, `usage_slot` alignment with prepared KRB5 tfms, and `setup_sgtable()` page-walking for vmalloc/kvmalloc buffers. This file underlies CephX and mount secret handling, so it is a key bridge between wire/auth code and kernel crypto primitives.

## `sources/bpf-next/net/ceph/crypto.h`
- Purpose: declares Ceph crypto key structure, size limits, and crypto API surface shared across libceph auth and messenger code.
- Important symbols and deps: `CEPH_MAX_KEY_LEN`, `CEPH_MAX_CON_SECRET_LEN`, `struct ceph_crypto_key` with AES vs AES256KRB5 union state, and prototypes for key lifecycle, `ceph_crypt*`, HMAC, and armor helpers.
- Integration, risks, study notes: this header is the contract tying `auth_x.c`, `ceph_common.c`, and `crypto.c` together; the union layout and fixed `krb5_tfms[3]` size must remain consistent with the usage arrays in CephX.
