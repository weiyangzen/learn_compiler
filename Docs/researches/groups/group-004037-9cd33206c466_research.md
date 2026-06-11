## `sources/bpf-next/net/bluetooth/smp.c`
- Purpose: Linux Bluetooth Security Manager Protocol implementation for LE and BR/EDR Secure Connections. It owns pairing state machines, crypto primitives, key generation/distribution, user-confirmation hooks, and L2CAP SMP channel lifecycle.
- Important symbols: `struct smp_dev` stores per-device OOB/crypto context; `struct smp_chan` stores per-connection pairing/session state. Flags such as `SMP_FLAG_SC`, `SMP_FLAG_INITIATOR`, `SMP_FLAG_WAIT_USER`, `SMP_FLAG_REMOTE_PK` drive the protocol state machine. `SMP_ALLOW_CMD()` gates legal inbound PDUs.
- Crypto layer: Implements LE SC functions `aes_cmac`, `smp_f4/f5/f6/g2/h6/h7` and legacy `smp_e/c1/s1/ah`. Byte-order handling is explicit via `swap_buf()`. `CMAC_MSG_MAX` hard-limits CMAC input size to 80 bytes.
- Integration points: uses kernel crypto APIs (`crypto_shash`, `crypto_kpp`), HCI/L2CAP connection objects, mgmt notifications (`mgmt_user_confirm_request`, `mgmt_new_ltk`, `mgmt_auth_failed`), and address/key stores (`hci_add_ltk`, `hci_add_irk`, `hci_add_link_key`). `smp_register()`/`smp_unregister()` install root SMP L2CAP channels on the device.
- Pairing flow: request/response builders (`build_pairing_cmd`, `build_bredr_pairing_cmd`) derive auth/key-distribution bits from HCI flags. Legacy pairing uses confirm/random/STK exchange; SC pairing adds public-key exchange, DHKey compute, numeric comparison/passkey/OOB handling, DHKey check, and optional cross-transport key derivation.
- Key distribution: `smp_distribute_keys()` sends/receives LTK/IRK/CSRK and handles SC-specific non-distributed generated keys (`SMP_SC_NO_DIST`). Completion triggers `smp_notify_keys()` and teardown.
- Robustness/risk points: heavy state coupling through flags and `allow_cmd` bitmaps; incorrect ordering causes silent protocol aborts. Sensitive material is explicitly freed with `kfree_sensitive`/`memzero_explicit`, but debug key paths are intentionally supported and require careful policy flags. There is explicit legacy fallback logic for SC false positives (`fixup_sc_false_positive`), showing interoperability workarounds.
- Study notes: read in layers: crypto helpers, pairing method selection tables (`gen_method`, `sc_method`), PDU handlers `smp_cmd_*`, then channel registration/teardown. The selftest block at the end is useful as executable spec vectors for all crypto helpers.

## `sources/bpf-next/net/bluetooth/smp.h`
- Purpose: wire-format and public interface header for Bluetooth SMP in this subtree.
- Important symbols: packed PDU structs for every SMP command (`smp_cmd_pairing`, `smp_cmd_public_key`, `smp_cmd_dhkey_check`, etc), command IDs `SMP_CMD_*`, auth/key-distribution bit masks, failure reason codes, and min/max key sizes.
- Internal key model: enum LTK types distinguishes STK, legacy LTK, responder LTK, SC P-256 LTK, and debug SC LTK. Inline helpers `smp_ltk_is_sc()` and `smp_ltk_sec_level()` convert stored key metadata into security level.
- Dependencies: relies on Bluetooth core types such as `bdaddr_t`, `struct hci_dev`, `struct hci_conn`, and `struct smp_ltk`.
- Integration role: exports the callable SMP API used by the rest of Bluetooth core: security escalation, pairing cancellation, RPA/OOB generation, BR/EDR forcing, and register/unregister hooks.
- Risks/study notes: all PDU structs are `__packed`, so field layout is ABI-relevant. The header mixes protocol constants with internal storage semantics, so separate on-the-wire vs in-kernel meanings when reading.

## `sources/bpf-next/net/bpf/Makefile`
- Purpose: build selection for `net/bpf` test-run support objects.
- Important configuration: `test_run.o` is built only with `CONFIG_BPF_SYSCALL`; `bpf_dummy_struct_ops.o` is added only when both `CONFIG_BPF_SYSCALL` and `CONFIG_BPF_JIT` are enabled.
- Integration role: ties user-facing `BPF_PROG_TEST_RUN` plumbing and dummy struct-ops testing support into the networking BPF subsystem.
- Risks/study notes: `bpf_dummy_struct_ops.o` being JIT-gated implies its trampoline-based tests depend on executable JIT/trampoline support and are not universally available.

## `sources/bpf-next/net/bpf/bpf_dummy_struct_ops.c`
- Purpose: dummy `struct_ops` backend used to test BPF struct-ops attachment, verifier behavior, and `test_run` execution against synthetic callbacks.
- Important symbols: global registration object `bpf_bpf_dummy_ops`; `bpf_struct_ops_test_run()` is the main entry for invoking attached programs through a generated trampoline; `bpf_dummy_ops_btf` caches module BTF.
- Argument handling: `dummy_ops_init_args()` imports userspace `ctx_in` as raw `u64` arguments plus optional state object. `check_test_run_args()` validates nullability against BTF/verifier metadata via `ctx_arg_info`.
- Execution path: builds a temporary `bpf_tramp_link`, prepares trampoline image with `bpf_struct_ops_prepare_trampoline()`, marks it executable via `arch_protect_bpf_trampoline()`, then calls into it through `dummy_ops_call_op()`.
- Verifier hooks: `bpf_dummy_verifier_ops` delegates generic context access checks to `bpf_tracing_btf_ctx_access()` and restricts BTF struct writes to `bpf_dummy_ops_state` bounds in `bpf_dummy_ops_btf_struct_access()`. `bpf_dummy_ops_check_member()` rejects attaching sleepable progs to non-sleepable members.
- Registration model: stub implementation functions in `__bpf_bpf_dummy_ops` define the member signatures; `late_initcall(bpf_dummy_struct_ops_init)` registers the struct-ops family.
- Risks/study notes: this file is test infrastructure but uses real trampoline/link machinery, so lifetime and ownership details matter. Note the explicit `bpf_prog_inc()`/`bpf_link_put()` balance and the dependence on BTF member names/types for validation.

## `sources/bpf-next/net/bpf/test_run.c`
- Purpose: central implementation of BPF program test execution across multiple program types: generic, skb, XDP, tracing, raw tracepoint, flow dissector, socket lookup, syscall, nf-hook, and struct-ops-adjacent helpers.
- Core helpers: `bpf_test_timer_*` amortize repeated runs and report average duration while handling reschedule and signal interruption. `bpf_test_finish()` copies result buffers/retval/duration back to userspace with size-clamping semantics.
- XDP path: `xdp_test_run_setup`, `xdp_test_run_batch`, and `bpf_test_run_xdp_live()` simulate live frame processing using a page pool and reusable `xdp_page_head` contexts. It supports XDP pass/drop/redirect/TX emulation and batched execution.
- skb path: `bpf_prog_test_run_skb()` builds a synthetic `sk_buff`, optionally non-linear with frags, maps selected `__sk_buff` fields in/out via `convert___skb_to_skb()` and `convert_skb_to___skb()`, then runs classifier/action/LWT/cgroup-skb programs.
- Context marshaling: `bpf_ctx_init()`/`bpf_ctx_finish()` allocate zero-padded max-sized context blobs and enforce userspace tail-zero validation. Similar validation helpers exist for `__sk_buff`, `bpf_flow_keys`, and `nf_hook_state`.
- Tracing/test hooks: exposes many small `bpf_fentry_test*`, `bpf_modify_return_test*`, and kfuncs purely to exercise attach conventions, return modification, destructor kfuncs, and BTF registration. `bpf_prog_test_run_init()` registers the kfunc/fmodret/dtor sets at late init.
- Raw TP/syscall specifics: raw tracepoint test-run can optionally pin execution to a CPU with `smp_call_function_single()` for non-sleepable programs; syscall test-run uses `bpf_prog_run_pin_on_cpu()`.
- Dependencies: touches many subsystems beyond core BPF: netdevices, page_pool/XDP, sk storage, cgroup storage, tracing/RCU, netfilter, sockets, and BTF/kfunc registration.
- Risks/study notes: this is heavily ABI-sensitive userspace test plumbing. Many paths reject unsupported flag combinations up front, and data/context copy rules are strict. Read by program type, not top-to-bottom; each `bpf_prog_test_run_*` function is effectively a separate harness.

## `sources/bpf-next/net/bridge/Kconfig`
- Purpose: Kconfig surface for the bridge subsystem and optional bridge features.
- Important configuration: `BRIDGE` selects `LLC` and `STP`. Optional booleans gate IGMP/MLD snooping, VLAN filtering, MRP, and CFM.
- Defaults: snooping defaults `y`; VLAN filtering, MRP, and CFM default `n`.
- Integration role: controls which bridge source files are compiled and which runtime features exist.
- Study notes: help text clarifies user-visible behavior and module names; `BRIDGE_CFM` is the feature gate for the CFM source files in this manifest.

## `sources/bpf-next/net/bridge/Makefile`
- Purpose: object composition for the bridge subsystem.
- Important configuration: `bridge.o` aggregates core files, with conditional additions for sysfs, netfilter, snooping, VLAN filtering, switchdev, MRP, and CFM. `br_netfilter.o` is split into core plus IPv6-specific object.
- Integration role: maps Kconfig booleans to concrete object inclusion and builds nested `netfilter/` subdir under `CONFIG_NETFILTER`.
- Study notes: `bridge-$(CONFIG_BRIDGE_CFM) += br_cfm.o br_cfm_netlink.o` is the direct linkage path for the CFM implementation described below.

## `sources/bpf-next/net/bridge/br.c`
- Purpose: high-level bridge subsystem initialization, notifier handling, bridge boolean option management, and module lifecycle.
- Important symbols: `br_device_event` handles netdevice notifications for bridge masters and bridge ports; `br_switchdev_event` and `br_switchdev_blocking_event` integrate external FDB/offload notifications; `br_boolopt_toggle/get/multi_toggle` expose option plumbing.
- Integration role: registers STP protocol handling, per-net teardown, bridge netfilter core, netdevice/switchdev notifiers, and bridge netlink. `module_init(br_init)` and `module_exit(br_deinit)` bracket subsystem lifetime.
- Bridge option model: user-facing `BR_BOOLOPT_*` values are translated into internal `BROPT_*` bits and sometimes helper calls (`br_multicast_toggle_vlan_snooping`, `br_mst_set_enabled`, `br_fdb_toggle_local_vlan_0`).
- Event handling: reacts to MTU/MAC/name/up-down/carrier/feature changes, VLAN upper events, IGMP resend, and unregister. Several paths notify userspace or recompute bridge state/FDB state.
- Risks/study notes: notifier code interleaves RTNL, RCU, and bridge spinlock domains, so locking assumptions matter. This file is orchestration code; most real work is delegated to helpers in other bridge files.

## `sources/bpf-next/net/bridge/br_arp_nd_proxy.c`
- Purpose: bridge-side ARP proxy/suppression and IPv6 ND suppression/proxy support.
- Important symbols: `br_recalculate_neigh_suppress_enabled()` computes a bridge-global optimization flag from per-port flags. `br_do_proxy_suppress_arp()` and `br_do_suppress_nd()` are the main packet handlers. `br_is_neigh_suppress_enabled()` resolves per-port/per-VLAN suppress state.
- ARP flow: validates ARP shape, suppresses flooding in specific zeronet/self/neighbor-suppress cases, optionally sends proxy ARP replies using `br_arp_send()`, and marks `BR_INPUT_SKB_CB(skb)->proxyarp_replied`.
- ND flow: identifies NS/NA messages with `br_is_nd_neigh_msg()`, suppresses certain floods, checks local IPv6 ownership, looks up neighbors/FDB entries, and can synthesize Neighbor Advertisements via `br_nd_send()`.
- Dependencies: bridge VLAN/FDB internals, ARP and ND neighbor tables, local address lookup on lower and upper devices, skb VLAN tagging helpers.
- Risks/study notes: behavior is feature-flagged and protocol-specific. The control bit `proxyarp_replied` is important integration state for later bridge forwarding logic. IPv4 and IPv6 paths intentionally differ in details like acceptable destination handling and message validation.

## `sources/bpf-next/net/bridge/br_cfm.c`
- Purpose: Connectivity Fault Management implementation for bridge ports, including MEP/peer-MEP lifecycle, CCM transmit/receive handling, defect detection, and bridge notifications.
- Important symbols: `br_cfm_mep` and `br_cfm_peer_mep` are managed in per-bridge hlist structures. Helpers `interval_to_us`, `interval_to_pdu`, `pdu_to_interval` normalize user configuration and wire encoding.
- CCM transmit path: `ccm_frame_build()` assembles Ethernet+CFM+CCM frames with optional status TLVs; `ccm_tx_work_expired()` periodically sends CCMs until the configured duration ends.
- CCM receive/defect path: `br_cfm_frame_rx()` parses inbound CFM frames for the bridge frame handler, checks MD level/version/opcode/MAID/peer MEP/interval, updates sequence/RDI/TLV status, and restarts peer timers. `ccm_rx_work_expired()` declares defects after 3.25 missed intervals.
- Management API: create/delete/configure MEPs, configure continuity check, add/remove peer MEPs, set RDI, start/stop periodic CCM transmit, count objects, and destroy per-port state on port deletion.
- Integration role: installs a frame handler for `ETH_P_CFM` only when at least one MEP exists, and notifies bridge userspace via `br_info_notify(... RTEXT_FILTER_CFM_STATUS)`.
- Risks/study notes: timers and delayed work are core to semantics; enable/disable transitions reset status and sequence counters. The implementation currently rejects VLAN-domain and Up-MEP configurations explicitly.

## `sources/bpf-next/net/bridge/br_cfm_netlink.c`
- Purpose: netlink attribute parsing and state export for bridge CFM configuration and status.
- Important symbols: nested `nla_policy` tables for each CFM command family, `br_cfm_parse()` dispatcher for inbound config messages, and `br_cfm_config_fill_info()` / `br_cfm_status_fill_info()` for outbound dumps.
- Parsing model: every nested parser validates mandatory attributes explicitly, zero-initializes the target config struct, decodes values with `nla_get_*` / `nla_memcpy`, then calls the corresponding `br_cfm_*` core function.
- Export model: emits one nested attribute block per MEP config/status record and per peer-MEP record. Status dumping can clear “seen” flags when `getlink` is true, making reads stateful.
- Dependencies: bridge CFM core APIs and uAPI attribute IDs; relies on rtnetlink/extack error reporting for user feedback.
- Risks/study notes: netlink schema is ABI-relevant. The state-clearing behavior in `br_cfm_status_fill_info()` means GETLINK consumers observe edge-triggered diagnostics, not just static state.

## `sources/bpf-next/net/bridge/br_device.c`
- Purpose: bridge master netdevice implementation: transmit path, device init/open/stop, feature negotiation, MTU/MAC handling, slave operations, FDB/MDB ndo hooks, and forward-path filling.
- Transmit path: `br_dev_xmit()` is the bridge egress datapath for locally originated packets. It clears bridge skb control state, honors netfilter hook indirection (`nf_br_ops`), runs ingress VLAN admission, optionally performs ARP/ND proxy-suppress logic, then forwards via FDB lookup, multicast MDB logic, or flooding.
- Device lifecycle: `br_dev_init()` allocates FDB/MDB/VLAN/multicast state; `br_dev_uninit()` tears it down. `br_dev_open()` and `br_dev_stop()` start/stop queueing, STP, and multicast snooping participation.
- Important symbols: exported RCU pointer `nf_br_ops`; `br_netdev_ops` wires the bridge into generic netdevice operations; `br_dev_setup()` initializes feature bits, lock/list heads, timers, defaults, and optional CFM/MRP lists.
- Feature/path integration: `br_fix_features()` recomputes bridge features from port set; `br_fill_forward_path()` resolves bridge forwarding/vlan behavior for path offload consumers.
- Netpoll support: conditional helpers allocate a `netpoll` per bridge port when the master is configured for netpoll.
- Risks/study notes: `br_dev_xmit()` mixes L2 forwarding, multicast snooping, VLAN filtering, and neighbor suppression in one hot path; the order is intentional. `br_dev_setup()` is the best map of bridge object initialization state before reading the rest of the subsystem.
