## `sources/bpf-next/net/netlink/af_netlink.c`
Core PF_NETLINK implementation: socket lifecycle, portid lookup, bind/connect/send/recv, multicast delivery, kernel socket registration, dump/ack machinery, procfs iteration, and optional BPF iterator exposure. It is the main ABI surface for userspace netlink semantics.

Key symbols/configuration: global `nl_table` indexed by protocol, `nl_table_lock` plus `nl_table_users` for table mutation exclusion, `struct listeners` RCU mask cache, `netlink_{create,release,bind,connect,sendmsg,recvmsg}`, `netlink_{unicast,broadcast,ack,rcv_skb}`, `__netlink_kernel_create()`, `__netlink_dump_start()`, and `__nlmsg_put()`. Important visible policy/ABI knobs include `NETLINK_*` sockopts, `NETLINK_SKB_DST`, extack TLVs, `/proc/net/netlink`, and `CONFIG_PROC_FS` / `CONFIG_BPF_SYSCALL` branches.

Dependencies/integration: uses `af_netlink.h` data structures, `genetlink.h` synchronization counters, `rhashtable`, RCU, notifier chains, per-net ops, SCM creds, LSM hook `security_netlink_send()`, and rtnetlink early init. Generic netlink and sock_diag sit directly on top of this file’s exported helpers.

Risks/study notes: concurrency is the hard part here, especially `bound`/`portid` lockless reads paired with barriers, RCU socket lookup/removal, and dump teardown ordering around `genl_sk_destructing_cnt`. Also study the split between hashed sockets and `mc_list`, vmalloc-backed skb destruction, and how extack/policy metadata gets attached to `NLMSG_ERROR` and `NLMSG_DONE`.

## `sources/bpf-next/net/netlink/af_netlink.h`
Defines the private netlink socket and per-protocol table state used by `af_netlink.c` and other netlink subsystems. It is the internal contract for netlink core, not a userspace UAPI header.

Important symbols: `enum` netlink flags (`NETLINK_F_*`), `NLGRPSZ()` / `NLGRPLONGS()` sizing macros, `struct netlink_sock`, `nlk_sk()` container helper, `nlk_test_bit()`, and `struct netlink_table`. `struct netlink_sock` carries ABI-relevant state such as `portid`, destination fields, multicast membership, dump callback state, protocol callbacks, and rhashtable/RCU linkage.

Dependencies/integration: relies on `struct sock`, `rhashtable`, and atomics; exported globals `nl_table` and `nl_table_lock` are shared across core, diag, and generic netlink. Multicast group sizing macros are reused in diag and policy dumping paths.

Risks/study notes: `struct sock` must stay first for container casting, and `groups` sizing depends on `NLGRPSZ()` semantics. When reading call sites, distinguish flag bits in `flags` from congestion bit(s) in `state`.

## `sources/bpf-next/net/netlink/diag.c`
Implements `AF_NETLINK` socket diagnostics via `sock_diag`, allowing dump of netlink sockets and selected per-socket metadata. It is read-only introspection code built around netlink core tables.

Key symbols: `sk_diag_fill()` builds `netlink_diag_msg`, `sk_diag_dump_groups()` and `sk_diag_put_flags()` export memberships/flags, `__netlink_diag_dump()` walks both the hashed socket table and the multicast-only list, and `netlink_diag_handler_dump()` starts multipart dumps through `netlink_dump_start()`. Flags mapped out include `NDIAG_FLAG_*` values derived from `netlink_sock` state.

Dependencies/integration: depends directly on `af_netlink.h`, `nl_table`, `nl_table_lock`, `rhashtable` walkers, and the generic dump framework in `af_netlink.c`. It registers itself as a `sock_diag_handler` for `AF_NETLINK`.

Risks/study notes: the two-pass enumeration matters because some multicast listeners are not hashed (`sk_hashed(sk)` check). Callback state uses `cb->args[]` with mixed meanings, so understanding resume behavior across multipart dumps is essential.

## `sources/bpf-next/net/netlink/genetlink.c`
Implements Generic Netlink on top of core netlink: family registration, command lookup/validation, multicast group allocation, per-socket family private storage, request dispatch, dump handling, and controller notifications. This is the kernel’s higher-level typed netlink framework.

Important symbols/configuration: global `genl_mutex`, `cb_lock`, `genl_fam_idr`, multicast bitmap state, `genl_register_family()` / `genl_unregister_family()`, `genlmsg_put()`, `genl_rcv()`, `genl_family_rcv_msg()`, `genl_get_cmd*()` resolution for legacy/full/small/split ops, and the built-in controller family `genl_ctrl`. `genl_ctrl_ops` exposes `CTRL_CMD_GETFAMILY` and `CTRL_CMD_GETPOLICY`, including policy advertisement.

Dependencies/integration: sits on `NETLINK_GENERIC` created by `netlink_kernel_create()` in per-net init, uses `af_netlink.c` dump engine and multicast-group resizing helpers, and relies on `policy.c` for policy dump state/writeout. Controller notifications fan out with `genlmsg_multicast_allns()` / `_netns()` depending on `family->netnsok`.

Risks/study notes: registration and teardown ordering are subtle, especially `cb_lock` vs `genl_mutex` and waiting on `genl_sk_destructing_cnt` before freeing family socket-private state. Command lookup compatibility is a major study area: legacy `genl_ops`, `small_ops`, and new `split_ops` are all normalized into split-op execution paths.

## `sources/bpf-next/net/netlink/genetlink.h`
Tiny synchronization bridge between generic netlink and core netlink. It only exposes the destruction counter and waitqueue needed so `af_netlink.c` can safely coordinate `NETLINK_GENERIC` socket release with family teardown.

Important symbols: `genl_sk_destructing_cnt` and `genl_sk_destructing_waitq`. These are incremented/decremented around generic-netlink socket removal paths in the visible sources.

Dependencies/integration: included by `af_netlink.c` and defined in `genetlink.c`. It exists purely to avoid circular implementation knowledge leaking through larger headers.

Risks/study notes: small header, but its globals are central to avoiding use-after-free during family unregister. Follow both decrement/wakeup sites before changing lifecycle code.

## `sources/bpf-next/net/netlink/policy.c`
Implements netlink policy advertisement: collection/deduplication of `nla_policy` tables, nested-policy discovery, serialized dump iteration, per-attribute size estimation, and encoding of policy metadata into netlink attributes. This is what backs `CTRL_CMD_GETPOLICY` and extack policy detail.

Key symbols: `struct netlink_policy_dump_state`, `netlink_policy_dump_add_policy()`, `netlink_policy_dump_get_policy_idx()`, `netlink_policy_dump_loop()`, `netlink_policy_dump_attr_size_estimate()`, `netlink_policy_dump_write_attr()`, and `netlink_policy_dump_write()`. Supported attribute typing and validation encodings cover nested policies, numeric ranges/masks, lengths, bitfields, and signed/unsigned types.

Dependencies/integration: consumes `struct nla_policy` and netlink attribute helpers from `<net/netlink.h>`, and is used directly by `genetlink.c` and indirectly by `af_netlink.c` extack TLV generation. Dump state is long-lived across multipart dumps.

Risks/study notes: nested-policy expansion is incremental and may reallocate state; error handling tries to preserve unwind semantics, so partial state after failure is intentional. Size estimation is approximate and guarded by `WARN_ON`, so callers must still handle `-ENOBUFS`.

## `sources/bpf-next/net/nfc/Kconfig`
Top-level Kconfig for the NFC networking subtree. It gates the NFC core, the digital protocol stack, and inclusion of the NCI/HCI and driver Kconfig trees.

Important configuration: `CONFIG_NFC` builds the base subsystem as `nfc`; `CONFIG_NFC_DIGITAL` builds `nfc_digital` and selects `CRC_CCITT` plus `CRC_ITU_T`. It then sources `net/nfc/nci/Kconfig`, `net/nfc/hci/Kconfig`, and `drivers/nfc/Kconfig`.

Dependencies/integration: `NFC_DIGITAL` depends on `NFC`; `NFC` has a permissive `RFKILL || !RFKILL` dependency so the menu is always available. Build outputs line up with the `net/nfc/Makefile`.

Risks/study notes: this file is mostly build topology, but the CRC selections are directly relevant to the visible digital stack’s checksum helpers. Module names exposed here (`nfc`, `nfc_digital`) matter for runtime packaging and autoloading.

## `sources/bpf-next/net/nfc/Makefile`
Build manifest for the NFC core subtree. It defines the objects making up the base subsystem and the optional digital stack.

Important configuration: `obj-$(CONFIG_NFC) += nfc.o`, `obj-$(CONFIG_NFC_DIGITAL) += nfc_digital.o`, and subdirectories for `nci/` and `hci/`. `nfc-objs` aggregates `core.o`, `netlink.o`, `af_nfc.o`, raw socket support, and LLCP components; `nfc_digital-objs` aggregates the visible digital implementation files.

Dependencies/integration: directly mirrors `Kconfig` selections. The composition shows that `af_nfc.c` and `core.c` are not standalone modules; they are linked into the `nfc` core image.

Risks/study notes: useful for scoping link-time dependencies and exported symbol providers. Missing objects like `netlink.o`/LLCP are intentionally outside this prompt, so avoid inferring their internals.

## `sources/bpf-next/net/nfc/af_nfc.c`
Registers `PF_NFC` and dispatches socket creation to protocol-specific NFC socket implementations. It is the NFC analogue of an address-family front door.

Key symbols: `proto_tab[]` indexed by `NFC_SOCKPROTO_MAX`, `proto_tab_lock`, `nfc_sock_create()`, `nfc_proto_register()`, `nfc_proto_unregister()`, and family registration via `af_nfc_init()` / `af_nfc_exit()`. `nfc_sock_create()` only permits `init_net`, so NFC sockets are not netns-aware here.

Dependencies/integration: depends on `struct nfc_protocol` from local NFC headers and standard socket family registration. Other NFC protocol modules must call `nfc_proto_register()` to populate `proto_tab`.

Risks/study notes: module refcounting around `proto_tab[proto]->owner` is explicit and easy to overlook. The `init_net` restriction is an exposed behavior choice, not just an implementation detail.

## `sources/bpf-next/net/nfc/core.c`
Main NFC core: device allocation/registration, power state, polling, target activation, data exchange, secure element management, rfkill integration, presence checking, and subsystem init/exit. It is the central state machine bridging low-level drivers, LLCP, and generic-netlink notifications.

Important symbols/configuration: global device list generation and mutex, `nfc_allocate_device()` / `nfc_register_device()` / `nfc_unregister_device()`, control paths like `nfc_dev_up/down()`, `nfc_start_poll()`, `nfc_activate_target()`, `nfc_data_exchange()`, `nfc_targets_found()`, secure-element APIs, and presence timer/work handlers. Initialization order in `nfc_init()` is `class_register` -> `nfc_genl_init` -> `rawsock_init` -> `nfc_llcp_init` -> `af_nfc_init`.

Dependencies/integration: depends on driver callbacks in `struct nfc_ops`, rfkill, LLCP helpers, raw sockets, the visible `af_nfc.c`, and many `nfc_genl_*` notification hooks from an unseen netlink implementation. Device release calls `nfc_genl_data_exit()` and frees per-device targets/SE state.

Risks/study notes: locking is mostly per-device `device_lock()`, with asynchronous timer/work paths for presence checks and user-visible notifications after state changes. Several operations intentionally reject work while `shutting_down`, polling, or with active targets, so lifecycle/state transitions are the main area to study.

## `sources/bpf-next/net/nfc/digital.h`
Private interface for the NFC digital protocol stack. It defines protocol constants, CRC helpers, command wrappers, and the cross-file function prototypes used by `digital_core.c`, `digital_dep.c`, and `digital_technology.c`.

Important symbols: command type constants (`DIGITAL_CMD_*`), framing/CRC related constants, `struct digital_data_exch`, `digital_send_cmd()`, initiator/target helper entry points, and inline CRC wrapper functions for A/B/F/no-CRC cases. `DIGITAL_DRV_CAPS_IN_CRC()` and `DIGITAL_DRV_CAPS_TG_CRC()` abstract whether hardware handles CRC.

Dependencies/integration: includes both `<net/nfc/nfc.h>` and `<net/nfc/digital.h>`, plus CRC libraries selected by Kconfig. The header is the glue contract among the digital implementation units and the driver-facing digital API.

Risks/study notes: many protocol semantics are encoded as macros rather than enums, so misreading bit meanings is easy. CRC helper selection is a recurring branch throughout the implementation and directly affects frame formatting.

## `sources/bpf-next/net/nfc/digital_core.c`
Implements the generic execution engine for the NFC digital stack: command queuing/completion, polling scheduler, CRC utilities, protocol selection on target discovery, and the `struct nfc_ops` adapter exposed to the NFC core. It is the orchestration layer beneath technology-specific and DEP-specific logic.

Key symbols: `struct digital_cmd`, command workqueues (`cmd_work`, `cmd_complete_work`), `digital_send_cmd()`, `digital_wq_cmd()`, `digital_wq_cmd_complete()`, polling helpers (`digital_poll_next_tech()`, `digital_wq_poll()`, `digital_start_poll()`), and exported device wrappers `nfc_digital_allocate/register/unregister/free_device()`. Protocol-to-framing/CRC mapping happens in `digital_target_found()`.

Dependencies/integration: depends on `digital.h`, driver ops in `struct nfc_digital_ops`, and the NFC core’s `nfc_allocate_device()` / `nfc_targets_found()` / `nfc_unregister_device()`. It routes technology-specific callbacks into `digital_technology.c` and DEP-specific callbacks into `digital_dep.c`.

Risks/study notes: command queue entries are heap-owned and completion happens asynchronously, so cleanup paths on send failure or unregister deserve close reading. Polling and active-target state are separate; `curr_protocol`, `poll_tech_count`, saved skb state, and callback-owned skbs together form the critical correctness surface.

## `sources/bpf-next/net/nfc/digital_dep.c`
Implements NFC-DEP initiator/target activation and data exchange, including ATR/PSL/DEP PDUs, chaining, ACK/NACK/ATN/RTOX handling, CRC/SOD framing, and payload-size negotiation. This is the most protocol-dense part of the digital stack.

Important symbols: packed PDU structs (`digital_atr_req/res`, `digital_psl_req/res`, `digital_dep_req_res`), payload-size maps, response-wait-time map, SOD helpers, `digital_in_send_atr_req()`, `digital_in_send_dep_req()`, `digital_tg_send_dep_res()`, and the large receive state machines `digital_in_recv_dep_res()` / `digital_tg_recv_dep_req()`. Mutable session state lives in `ddev` fields such as `curr_nfc_dep_pni`, `dep_rwt`, `local_payload_max`, `remote_payload_max`, `saved_skb`, and `chaining_skb`.

Dependencies/integration: builds on `digital_core.c` command submission and NFC core events like `nfc_dep_link_is_up()` / `nfc_tm_activated()` / `nfc_tm_data_received()`. It also uses local/general bytes hooks from the NFC core for ATR exchange.

Risks/study notes: retry logic is subtle and asymmetric between initiator and target, especially around timeout vs CRC failure and re-sending `saved_skb`. Chaining, PNI advancement, and DID/NAD rejection rules are easy sources of protocol regressions.

## `sources/bpf-next/net/nfc/digital_technology.c`
Implements technology-specific discovery/listen flows outside NFC-DEP: NFCA anticollision/select, NFCB SENSB/ATTRIB, NFCF SENSF, ISO15693 inventory, ISO-DEP start-of-data handling, and target-mode listen responders for A/F. It is the protocol front-end feeding `digital_target_found()` and DEP activation.

Key symbols: packed request/response structs for SDD/SEL/SENSB/ATTRIB/SENSF/ISO15693, initiator entry points like `digital_in_send_sens_req()` / `_sensb_req()` / `_sensf_req()` / `_iso15693_inv_req()`, and target-mode responders like `digital_tg_recv_sens_req()` / `_sensf_req()` / `_md_req()`. ISO-DEP helpers `digital_in_iso_dep_pull_sod()` and `_push_sod()` are also here.

Dependencies/integration: uses `digital.h` plus the orchestration in `digital_core.c`; successful discovery feeds `digital_target_found()` or subsequent DEP setup in `digital_dep.c`. Target-mode flows re-enter DEP handling through `digital_tg_recv_atr_req()`.

Risks/study notes: many wire-format decisions depend on whether hardware provides CRC, so the same technology path can frame differently. Some paths intentionally ignore or simplify parts of the spec, such as target-mode SEL handling and lack of ISO-DEP R/S-block support, which is important when judging interoperability limits.

## `sources/bpf-next/net/nfc/hci/Kconfig`
Kconfig for the NFC HCI layer. It enables the HCI implementation and an optional SHDLC link layer.

Important configuration: `CONFIG_NFC_HCI` depends on `NFC` and builds a tristate HCI stack; `CONFIG_NFC_SHDLC` depends on `NFC_HCI`, selects `CRC_CCITT`, and is a bool for SHDLC transport support. Module/build naming is implied by the corresponding Makefile.

Dependencies/integration: sourced from the top-level NFC Kconfig. SHDLC selection only appears when HCI is enabled.

Risks/study notes: small file, but it explains why `hci/Makefile` conditionally adds `llc_shdlc.o`. The CRC selection is a build-time dependency for that transport.

## `sources/bpf-next/net/nfc/hci/Makefile`
Build manifest for the NFC HCI layer. It shows the object composition of the HCI implementation and the optional SHDLC transport.

Important configuration: `obj-$(CONFIG_NFC_HCI) += hci.o`; core HCI objects are `core.o hcp.o command.o llc.o llc_nop.o`, with `llc_shdlc.o` added only when `CONFIG_NFC_SHDLC` is set. This makes `hci.o` a composite object, not a single source file.

Dependencies/integration: directly matches `hci/Kconfig` toggles and plugs into the parent `net/nfc/Makefile` via `obj-$(CONFIG_NFC_HCI) += hci/`. It is purely build wiring.

Risks/study notes: useful mainly for mapping which source files are part of the HCI image and which are transport-conditional. No runtime behavior is defined here, but it defines link boundaries for symbol resolution.
