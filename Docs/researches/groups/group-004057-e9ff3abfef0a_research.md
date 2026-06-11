## `sources/bpf-next/net/dsa/tag_8021q.c`
Purpose: shared DSA helper/tagger core for switches that encode source/bridge metadata in 802.1Q VLAN IDs rather than a proprietary header. It defines the synthetic VID bit layout, RX/TX helpers, per-switch registration/setup, and reference-counted VLAN programming for shared CPU/DSA ports.

Important symbols/configuration: `DSA_8021Q_*` bit macros define VID packing for reserved bits, `switch_id`, `vbid`, and `port`; `dsa_tag_8021q_bridge_vid()` and `dsa_tag_8021q_standalone_vid()` generate bridge/standalone VIDs; `dsa_8021q_rcv()` strips/decodes VLAN tags and preserves pre-known `source_port`/`switch_id`; `dsa_tag_8021q_register()` allocates `struct dsa_8021q_context` and installs standalone VLANs plus conduit RX filters. CPU/DSA-port VLAN entries are tracked in `ctx->vlans` with `refcount_t` so multiple users can share hardware programming safely.

Dependencies/integration: relies on DSA core types (`dsa_switch`, `dsa_port`, notifier VLAN info, bridge numbering), switch callbacks `tag_8021q_vlan_add/del`, and VLAN helpers like `vlan_insert_tag()`, `vlan_vid_add/del()`. Other taggers in this subset (`ocelot_8021q`, `sja1105`, `vsc73xx_8021q`) consume these helpers instead of duplicating encoding logic.

Risks: setup rollback is partial in `dsa_tag_8021q_register()` because `ctx` is freed on setup failure but any already-programmed per-port state depends on lower-layer cleanup behavior; `dsa_tag_8021q_bridge_join()` ignores delete failure for the old standalone VID; RX decoding distinguishes “precise” vs bridge-domain source info, so callers must initialize `source_port/switch_id/vbid` exactly as documented. The fake VID space is tightly bounded by bit allocation (`switch_id` 0..7, `port` 0..15, `vbid` 0..7).

Study notes: this file is the semantic center for VLAN-based DSA tagging. Read it before vendor taggers that call `dsa_8021q_xmit()`, `dsa_8021q_rcv()`, or `dsa_tag_8021q_find_user()`.

## `sources/bpf-next/net/dsa/tag_8021q.h`
Purpose: private header exposing the reusable tag_8021q helper API to vendor taggers and DSA internals.

Important symbols: TX/RX helpers `dsa_8021q_xmit()` and `dsa_8021q_rcv()`, user-device resolution helper `dsa_tag_8021q_find_user()`, plus switch-wide notifier entry points `dsa_switch_tag_8021q_vlan_add/del()`.

Dependencies/integration: includes `<net/dsa.h>` and local `switch.h`; consumers are taggers that use standardized VLAN-based metadata instead of proprietary headers.

Risks/study notes: no inline logic here; main value is showing the supported contract surface. Pair with `tag_8021q.c` to understand which behavior is reusable vs vendor-specific.

## `sources/bpf-next/net/dsa/tag_ar9331.c`
Purpose: DSA tag driver for Atheros AR9331’s 2-byte header inserted at frame head.

Important symbols/configuration: fixed header length/version (`AR9331_HDR_LEN`, `AR9331_HDR_VERSION`), bit masks for version, priority/type, `FROM_CPU`, reserved nibble, and port number. `ar9331_tag_xmit()` pushes a little-endian 16-bit header with version, CPU-origin bit, reserved bits, and destination port; `ar9331_tag_rcv()` validates version and rejects frames marked `FROM_CPU`.

Dependencies/integration: uses DSA helpers `dsa_user_to_port()` and `dsa_conduit_find_user()`, and registers through `module_dsa_tag_driver()` with `DSA_TAG_PROTO_AR9331`.

Risks: the reserved field behavior is hardware-quirky and documented as differing from AR8216; receive path assumes switch index 0 and only extracts port, not richer metadata; malformed header drops are silent except `netdev_warn_once()`.

Study notes: small, self-contained example of a fixed 2-byte in-band tagger.

## `sources/bpf-next/net/dsa/tag_brcm.c`
Purpose: Broadcom-family DSA tagger supporting multiple incompatible Broadcom wire formats: normal 4-byte in-frame tag, legacy 6-byte tag, legacy+FCS variant, and prepend variant.

Important symbols/configuration: `BRCM_TAG_LEN`, `BRCM_LEG_TAG_LEN`, ingress/egress opcode and reason-code bit definitions. `brcm_tag_xmit_ll()` and `brcm_tag_rcv_ll()` are shared helpers for 4-byte formats; legacy RX/TX paths handle 6-byte format and optional appended FCS regeneration via `crc32_le()`. Build-time inclusion is heavily gated by `CONFIG_NET_DSA_TAG_BRCM*`.

Dependencies/integration: depends on DSA etype-header helpers (`dsa_alloc_etype_header`, `dsa_strip_etype_header`, `dsa_etype_header_pos_rx`), queue mapping helpers, VLAN header inspection, and `dsa_conduit_find_user()`. Multiple `dsa_device_ops` instances are aggregated into `module_dsa_tag_drivers()`.

Risks: many subtly different layouts share code paths, so offset handling is error-prone; receive validation drops reserved reason codes and unexpected opcodes; the legacy RX path strips an internal VID 0 tag specially, which is hardware-specific policy. Padding/FCS handling matters because switch minimum-length checks happen after tag stripping.

Study notes: this is a good example of one source file hosting a protocol family under Kconfig control.

## `sources/bpf-next/net/dsa/tag_dsa.c`
Purpose: Marvell DSA/EDSA tag driver implementing classic 4-byte DSA headers and the 8-byte ethertype-prefixed EDSA form.

Important symbols/configuration: `enum dsa_cmd` and `enum dsa_code` document command/reason semantics; `dsa_xmit_ll()` converts either untagged frames or existing 802.1Q tags into DSA headers and can emit `FROM_CPU` or `FORWARD`; `dsa_rcv_ll()` decodes source device/port, mirror/trap status, trunk/LAG indication, and reconstructs 802.1Q tags when the DSA “tagged” bit is set. `CONFIG_NET_DSA_TAG_DSA` and `CONFIG_NET_DSA_TAG_EDSA` decide which variants register.

Dependencies/integration: uses Marvell constants from `<linux/dsa/mv88e6xxx.h>`, LAG lookup via `dsa_lag_by_id()`, and DSA generic helpers for etype-header insertion/removal and forwarding marks.

Risks: RX logic multiplexes several semantics into the same bits, so reserved TO_CPU codes are dropped conservatively; tag reconstruction updates checksum manually for `CHECKSUM_COMPLETE`; CPU TX behavior changes under `skb->offload_fwd_mark`, using virtual switch-device IDs for bridge offload.

Study notes: this file is more protocol-rich than most taggers and documents the DSA header contract well.

## `sources/bpf-next/net/dsa/tag_gswip.c`
Purpose: DSA tagger for Intel/Lantiq GSWIP V2 PMAC headers.

Important symbols/configuration: TX uses a 4-byte special tag (`GSWIP_TX_HEADER_LEN`) with CPU source ID, ELAN destination group, explicit port-map enable, and destination port mask; RX expects an 8-byte header and extracts source port from byte 7 via `GSWIP_RX_SPPID_MASK`.

Dependencies/integration: straightforward use of `dsa_xmit_port_mask()` and `dsa_conduit_find_user()`, registered as `DSA_TAG_PROTO_GSWIP`.

Risks: asymmetrical TX/RX header lengths reflect hardware behavior and are easy to misuse; receive path assumes switch index 0 and does not mark offload forwarding explicitly.

Study notes: demonstrates a case where `needed_headroom` is sized for RX’s larger header even though TX writes fewer bytes.

## `sources/bpf-next/net/dsa/tag_hellcreek.c`
Purpose: trailer-tag driver for Hirschmann Hellcreek TSN switches.

Important symbols/configuration: one-byte trailer (`HELLCREEK_TAG_LEN`) appended on TX as a destination port mask; RX reads lower 2 bits as source port and trims the tail. `hellcreek_xmit()` forces software checksum completion before appending, because the switch strips the trailer after checksum generation.

Dependencies/integration: relies on tailroom tagging and `pskb_trim_rcsum()`; marks frames as hardware-forwarded on RX.

Risks: only 2 bits of source port are used, so this is inherently small-port-count hardware; trailer-based tagging can interact badly with checksum offload if the pre-checksum step is skipped.

Study notes: useful contrast with head-inserted taggers; checksum handling is the key behavioral detail.

## `sources/bpf-next/net/dsa/tag_ksz.c`
Purpose: consolidated DSA tagger for several Microchip switch families (`ksz8795`, `ksz9477`, `ksz9893`, `lan937x`), including tail tags, optional PTP timestamp trailers, and deferred TX for hardware timestamp workflows.

Important symbols/configuration: `struct ksz_tagger_private` stores exported `ksz_tagger_data`, hardware-timestamp enable state, and a `kthread_worker`; `ksz_connect()/ksz_disconnect()` allocate that worker and expose callbacks to the switch driver. Family-specific TX/RX functions differ in tag size/encoding, but share `ksz_common_rcv()`, `ksz_xmit_timestamp()`, `ksz_rcv_timestamp()`, and `ksz_defer_xmit()`.

Dependencies/integration: tightly coupled to `<linux/dsa/ksz_common.h>` and SKB control-block data/macros (`KSZ_SKB_CB`), PTP helpers, per-switch `tagger_data`, and deferred worker callbacks supplied by the switch driver. Registration exports four `dsa_device_ops` in one module.

Risks: timestamp logic modifies/corrects PTP packets and depends on external switch-driver callbacks; deferred TX returns `NULL` intentionally once work is queued, so caller semantics matter; different families reuse some RX paths (`ksz9477_rcv` for `ksz9893` and `lan937x`), meaning trailer compatibility assumptions are important.

Study notes: this is one of the richer tagger implementations in the subset. Follow the data flow across `KSZ_SKB_CB`, worker queuing, and per-family tail-tag formats.

## `sources/bpf-next/net/dsa/tag_lan9303.c`
Purpose: DSA tagger for LAN9303, which uses a standard 802.1Q tag format but assigns special semantics to the VID bits.

Important symbols/configuration: TX chooses between ALR lookup (`LAN9303_TAG_TX_USE_ALR`) and direct-port/STP-override mode via `lan9303_xmit_use_arl()`, based on whether the chip is bridged and destination is unicast. RX extracts source port from the decoded VLAN TCI and treats IGMP/STP trap bits as “not forwarded by hardware”.

Dependencies/integration: depends on `struct lan9303` in switch private data for `is_bridged`, DSA etype-header helpers, and generic VLAN extraction paths (`skb_vlan_tag_present()` vs parsing header).

Risks: behavior depends on bridge state held in the switch private struct; hardware-specific overloading of VID bits means coexistence with normal VLAN handling is delicate; receive path trusts low 2 bits as source port.

Study notes: conceptually adjacent to `tag_8021q.c`, but this file implements a chip-specific, non-shared VLAN-tag interpretation.

## `sources/bpf-next/net/dsa/tag_mtk.c`
Purpose: Mediatek DSA tagger using a 4-byte special tag that can be combined with an existing 802.1Q/802.1ad header.

Important symbols/configuration: `mtk_tag_xmit()` distinguishes untagged, `0x8100`, and `0x88a8` VLAN protocols and only allocates extra headroom for untagged frames; byte 0 encodes whether the special tag is combined with a VLAN TPID, byte 1 carries destination port mask. RX removes the special tag, strips the inserted ethertype header, and extracts source port from low 3 bits.

Dependencies/integration: uses DSA etype-header helpers and `dsa_conduit_find_user()`. Queue mapping is set to the destination port index on TX.

Risks: TX behavior depends on preexisting skb protocol and assumes the switch expects combined parsing of VLAN+special tag; receive path ignores any richer metadata beyond port number.

Study notes: notable for not always growing headroom, depending on whether an outer VLAN header already exists.

## `sources/bpf-next/net/dsa/tag_mxl-gsw1xx.c`
Purpose: MaxLinear GSW1xx special-tag driver using an 8-byte in-frame header.

Important symbols/configuration: tag ethertype is `ETH_P_MXLGSW`; TX word 1 carries enabled port map plus learning-disable; RX validates ethertype and reads source port from `GSW1XX_RX_PORT_MAP` in word 1.

Dependencies/integration: relies on DSA etype-header insertion/removal and `dsa_conduit_find_user()`. Registered as `DSA_TAG_PROTO_MXL_GSW1XX`.

Risks: RX variable named “port map” is treated as a single port identifier here, so the hardware contract must guarantee only one source bit/value; failure paths log ratelimited tag dumps, which is helpful but still indicates strict validation.

Study notes: simple modern vendor tagger with explicit diagnostics.

## `sources/bpf-next/net/dsa/tag_mxl862xx.c`
Purpose: MaxLinear MxL862xx special-tag driver with an 8-byte header encoding sub-interface and CPU ingress/egress port information.

Important symbols/configuration: TX computes `sub_interface = dp->index + 16 - cpu_port`, stores it in word 2, and stores CPU port in word 3; RX validates `ETH_P_MXLGSW`, extracts source port from `MXL862_IGP_EGP`, and preserves hardware-offload mark for non-link-local traffic.

Dependencies/integration: depends on both user-port and CPU-port `dsa_port` objects, DSA etype-header helpers, and `dsa_conduit_find_user()`.

Risks: the sub-interface formula is hardware-specific and easy to misread; RX only uses the encoded port number and ignores other tag words. Source device is assumed to be local switch 0.

Study notes: compare with `tag_mxl-gsw1xx.c`; same ethertype family, different field meanings.

## `sources/bpf-next/net/dsa/tag_none.c`
Purpose: no-op tagger for switches without hardware tag support.

Important symbols/configuration: `dsa_user_notag_xmit()` returns the original SKB unchanged; only `.xmit` is defined in `none_ops`.

Dependencies/integration: registered as `DSA_TAG_PROTO_NONE`; comment explicitly warns this should not be used for new switches and points readers to `tag_8021q.c`.

Risks/study notes: intentionally minimal. Important mainly as a fallback/legacy protocol registration.

## `sources/bpf-next/net/dsa/tag_ocelot.c`
Purpose: tagger for NXP Ocelot/Seville switches using an NPI injection/extraction header pair, not VLAN-based tagging.

Important symbols/configuration: `ocelot_xmit_common()` prepends a short prefix plus full injection header, filling source, QoS class, VLAN TCI/tag type, optional PTP rewrite op, and later destination mask (`ocelot_ifh_set_dest` or `seville_ifh_set_dest`). `ocelot_rcv()` reverses conduit RX mangling, parses extraction metadata, restores skb layout/checksum, sets source user port, and optionally rewrites visible VLAN state from extraction metadata when VLAN filtering is enabled.

Dependencies/integration: closely tied to `<linux/dsa/ocelot.h>` helpers/macros and Ocelot SKB CB state (`OCELOT_SKB_CB`). `promisc_on_conduit = true` indicates conduit filter requirements.

Risks: RX path performs multiple manual head/data pointer adjustments and checksum bookkeeping; VLAN rewrite behavior depends on whether classified VLAN should override packet header state; some reflected frames from bare conduit are intentionally dropped without logs.

Study notes: this is the non-8021q Ocelot path. Compare against `tag_ocelot_8021q.c` for the alternate VLAN-based design.

## `sources/bpf-next/net/dsa/tag_ocelot_8021q.c`
Purpose: Ocelot-family VLAN-based tagger that reuses `tag_8021q` helpers while preserving operation under VLAN-aware bridging through deferred TX for special cases.

Important symbols/configuration: `struct ocelot_8021q_tagger_private` stores exported tagger data and an xmit worker; `ocelot_xmit()` usually emits an 802.1Q tag with standalone VID plus PCP, but defers PTP/link-local frames via `ocelot_defer_xmit()`. RX delegates to `dsa_8021q_rcv()` then resolves the user port via `dsa_conduit_find_user()`.

Dependencies/integration: depends on `tag_8021q.c`, `<linux/dsa/ocelot.h>`, worker callbacks supplied by the switch driver, and `ocelot_ptp_rew_op()`. Registered as `DSA_TAG_PROTO_OCELOT_8021Q`.

Risks: deferred TX path must exist for PTP/link-local traffic or those packets are dropped; unlike the NPI tagger, source resolution here assumes precise switch/port info from the synthetic VID.

Study notes: this file shows how vendor taggers can become thin wrappers once `tag_8021q` exists.

## `sources/bpf-next/net/dsa/tag_qca.c`
Purpose: QCA8K DSA tagger handling regular data packets plus management/MIB autocast packets delivered over the same header format.

Important symbols/configuration: `qca_tag_xmit()` inserts `QCA_HDR_LEN` after source MAC with version, `FROM_CPU`, and destination-port mask. RX validates version, branches on packet type: register-read/write ACK packets invoke `rw_reg_ack_handler`, MIB packets invoke `mib_autocast_handler`, and ordinary packets resolve source port and strip the tag. `qca_tag_connect()/disconnect()` allocate/free `struct qca_tagger_data` in `ds->tagger_data`.

Dependencies/integration: uses public QCA tag definitions from `<linux/dsa/tag_qca.h>` and switch-specific callbacks stored in `tagger_data`.

Risks: management/MIB packets are consumed internally and never reach the normal data path; this requires switch-driver cooperation to populate handlers. Data RX path does not set offload_fwd_mark, so forwarding semantics are left implicit.

Study notes: important example where `tagger_data` is used for sideband management transport, not just TX worker state.

## `sources/bpf-next/net/dsa/tag_rtl4_a.c`
Purpose: Realtek proprietary 4-byte protocol-A tagger for RTL8366RB-style devices.

Important symbols/configuration: header is `ETH_P_REALTEK` plus a 16-bit protocol/port word; TX pads to minimum Ethernet length, inserts protocol `0xa`, and writes destination mask/port bits. RX treats non-Realtek ethertype as pass-through, validates protocol nibble, extracts port, strips header, and sets offload mark.

Dependencies/integration: standard DSA etype-header helpers and `dsa_conduit_find_user()`.

Risks: protocol interpretation is partly reverse-engineered per file comment; RX permissively passes through non-Realtek ethertypes rather than dropping, which matters if the conduit sees mixed traffic.

Study notes: contrast with `tag_rtl8_4.c`; same ethertype family, incompatible format.

## `sources/bpf-next/net/dsa/tag_rtl8_4.c`
Purpose: Realtek 8-byte protocol-4 tagger supporting both head-inserted (`rtl8_4`) and trailer (`rtl8_4t`) layouts for RTL8365MB-style devices.

Important symbols/configuration: `rtl8_4_write_tag()` centralizes tag construction with Realtek ethertype, protocol `0x04`, `KEEP`, `LEARN_DIS`, and forwarding mask; `rtl8_4_read_tag()` validates ethertype/protocol, interprets reason code (`FORWARD` vs `TRAP`), resolves source port, and conditionally sets offload mark. Separate TX/RX paths differ only in tag placement and checksum handling.

Dependencies/integration: uses both headroom and tailroom DSA patterns, plus checksum completion for trailing-tag TX when `CHECKSUM_PARTIAL`.

Risks: TX/RX bitfields are asymmetric (`RX` is forwarding mask on TX, `TX` is ingress port on RX); trailer version requires linearization/trim and is sensitive to checksum/offload correctness.

Study notes: a clear example of protocol reuse across two physical placements.

## `sources/bpf-next/net/dsa/tag_rzn1_a5psw.c`
Purpose: Renesas RZ/N1 A5PSW tagger using an 8-byte struct-like header between source MAC and EtherType.

Important symbols/configuration: `struct a5psw_tag` has four 16-bit fields; TX pads frames, inserts `ETH_P_DSA_A5PSW`, sets force-forward in `ctrl_data`, and writes destination port mask into `ctrl_data2_lo`. RX validates tag marker, extracts port from `ctrl_data`, strips header, and marks forwarded traffic.

Dependencies/integration: DSA etype-header helpers, `FIELD_PREP/GET`, `dsa_conduit_find_user()`.

Risks: TX writes port info in `ctrl_data2_lo` while RX reads port from `ctrl_data`, matching the comment that the same field macro is reused in both directions but making the bidirectional format asymmetric and easy to misread.

Study notes: good case for inspecting the vendor hardware manual if behavior needs modification.

## `sources/bpf-next/net/dsa/tag_sja1105.c`
Purpose: combined tagger for NXP SJA1105 and SJA1110 families, mixing shared `tag_8021q` VLAN tagging with special handling for management traffic, meta/timestamp follow-up frames, and SJA1110 in-band control extensions.

Important symbols/configuration: `struct sja1105_tagger_private` holds exported `sja1105_tagger_data`, a meta-frame pairing state machine (`stampable_skb` under `meta_lock`), and an xmit worker. `sja1105_xmit()`/`sja1110_xmit()` use VLAN-based `dsa_8021q_xmit()` for normal traffic but special-case link-local management packets; SJA1110 may prepend `ETH_P_SJA1110` headers and append trailers containing timestamps/port/switch info. RX paths decode either synthetic VLAN tags, meta follow-up frames, or SJA1110 in-band control headers, then resolve users via `dsa_tag_8021q_find_user()`.

Dependencies/integration: heavily depends on `<linux/dsa/sja1105.h>`, `<linux/dsa/8021q.h>`, packing helpers, per-switch deferred TX and meta timestamp callbacks, and DSA bridge/VLAN state. `flow_dissect` hooks adjust protocol offset expectations for the stack.

Risks: most complex state machine in this subset. Meta-frame pairing relies on strict hardware ordering and a single buffered `stampable_skb`; unexpected meta/link-local sequences log and drop. Management traffic path differs materially from data traffic, and SJA1110 adds yet another parallel extension format with header/trailer trimming and `host_only` semantics.

Study notes: treat this as three layers: shared VLAN tagging, link-local management special path, and SJA1110 control-extension path. Reading top-down is essential.

## `sources/bpf-next/net/dsa/tag_trailer.c`
Purpose: generic 4-byte trailer tagger.

Important symbols/configuration: TX appends fixed bytes `0x80`, port mask, `0x10`, `0x00`; RX linearizes, validates the trailer pattern, extracts source port from low 3 bits, trims, and resolves user device.

Dependencies/integration: trailer-based DSA driver with `needed_tailroom = 4`.

Risks: no explicit offload mark is set on RX; strict magic-byte validation means any format drift causes silent drops.

Study notes: extremely small baseline trailer implementation.

## `sources/bpf-next/net/dsa/tag_vsc73xx_8021q.c`
Purpose: VLAN-based tagger for VSC73XX switches built on the shared `tag_8021q` helper API.

Important symbols/configuration: TX uses `dsa_tag_8021q_standalone_vid()` for ordinary traffic and switches to bridge VID for offloaded forwarding under VLAN-unaware bridges; if bridge VLAN filtering is enabled, it leaves the skb unchanged and relies on hardware VLAN forwarding. RX delegates decoding to `dsa_8021q_rcv()` and user lookup to `dsa_tag_8021q_find_user()`.

Dependencies/integration: thin wrapper around `tag_8021q` helpers; registered as `DSA_TAG_PROTO_VSC73XX_8021Q`.

Risks: forwarding behavior depends on `skb->offload_fwd_mark` and bridge VLAN mode, so packet treatment differs between standalone, VLAN-aware bridge, and VLAN-unaware bridge cases.

Study notes: this is the simplest consumer of the shared 802.1Q tagging framework.

## `sources/bpf-next/net/dsa/tag_xrs700x.c`
Purpose: one-byte trailer tagger for XRS700x switches.

Important symbols/configuration: TX appends destination port mask byte; RX reads the trailer byte, derives source port from first set bit via `ffs() - 1`, trims it, and marks frame as already forwarded by hardware.

Dependencies/integration: pure tail-tag flow using `dsa_conduit_find_user()`.

Risks: source-port decode assumes exactly one bit set; malformed/multi-bit trailers pick the least significant set bit rather than rejecting.

Study notes: minimal implementation but with a non-obvious `ffs()` semantic.

## `sources/bpf-next/net/dsa/tag_yt921x.c`
Purpose: Motorcomm YT921x extended CPU-port tagger using an 8-byte header carrying VLAN, port, priority, and reason-code state.

Important symbols/configuration: ethertype `ETH_P_YT921X`; TX fills tag words with forward code, enabled code bit, skb priority, and destination port mask. RX validates ethertype and port-valid bit, extracts source port and priority, then interprets reason code to decide whether to set offload mark (`FORWARD`, `PORT_COPY`, `FDB_COPY`) or leave the packet for software forwarding (`UNK_UCAST`, `UNK_MCAST`).

Dependencies/integration: standard DSA etype-header helpers and `dsa_conduit_find_user()`.

Risks: comment explicitly says the code set is incomplete/partly unknown; hardware does not distinguish TRAP vs COPY for some actions, so switch-driver configuration must avoid COPY when software switching is required.

Study notes: good example of a tagger exposing partial reverse-engineering status directly in code comments.

## `sources/bpf-next/net/dsa/trace.c`
Purpose: helper implementations backing DSA tracepoints.

Important symbols/configuration: `dsa_db_print()` formats `struct dsa_db` variants (`PORT`, `LAG`, `BRIDGE`) into a fixed-size buffer; `dsa_port_kind()` maps `dsa_port->type` to stable strings.

Dependencies/integration: these are used by tracepoint assignments in `trace.h`, so formatting logic is centralized out of the macros.

Risks/study notes: tiny file, but it defines user-visible trace string content, so changes affect observability tooling.

## `sources/bpf-next/net/dsa/trace.h`
Purpose: tracepoint definition header for DSA address/VLAN hardware operations and refcount transitions.

Important symbols/configuration: `TRACE_SYSTEM dsa`, `DSA_DB_BUFSIZ`, helper declarations from `trace.c`, and several event classes: `dsa_port_addr_op_hw`, `dsa_port_addr_op_refcount`, `dsa_port_addr_del_not_found`, `dsa_vlan_op_hw`, `dsa_vlan_op_refcount`. Concrete events cover FDB/MDB add/delete, LAG FDB operations, VLAN add/delete, refcount bumps/drops, and not-found cases.

Dependencies/integration: depends on `<linux/tracepoint.h>`, DSA core types, `switchdev_obj_port_vlan`, and `refcount_t`. It uses the standard kernel trace include pattern with `TRACE_INCLUDE_PATH .` and `trace/define_trace.h`.

Risks: trace payload schemas are ABI-like for tracing consumers; changing field names/semantics has tooling impact. One `TP_printk` for VLAN ops omits `err` from the printed format even though it is stored in the entry.

Study notes: useful for understanding which DSA events the maintainers considered operationally important.

## `sources/bpf-next/net/dsa/user.c`
Purpose: main implementation of DSA user-facing netdevices. It creates/destroys user ports, manages PHY/phylink, TX path/tagger hookup, VLAN/FDB/MDB offload coordination, tc offload, notifier handling, MTU normalization, DCB, timestamping, and conduit/LAG/bridge topology reactions.

Important symbols/configuration: `struct dsa_switchdev_event_work` and `struct dsa_standalone_event_work` queue asynchronous FDB/MDB/host-address work; `dsa_user_xmit()` is the hot TX path that stamps, ensures writable head/tail, invokes `p->xmit`, then enqueues to the conduit. `dsa_user_setup_tagger()` copies tagger headroom/tailroom/xmit ops from the CPU port; `dsa_user_create()` allocates/registers the netdevice and wires phylink; `dsa_user_change_conduit()`, `dsa_user_change_mtu()`, and notifier handlers implement live topology and conduit migration. Switchdev handlers split between blocking object/attribute operations and async FDB events.

Dependencies/integration: this is a central DSA-core file. It depends on conduit/port/switch/tag/user helpers, phylink, switchdev, netdevice notifier APIs, tc flower/matchall, VLAN core, bridge/LAG/HSR, netpoll, DCB, and many switch-driver callbacks in `ds->ops`. It is the main consumer of tagger `needed_headroom`, `needed_tailroom`, `.xmit`, and protocol overhead.

Risks: large surface area and many mixed sync/async code paths. Host address syncing, standalone VLAN filtering, and bridge/LAG offload all have rollback/error handling that can leave partial state if a lower callback misbehaves. Conduit migration and LAG-conduit logic are particularly subtle because they retarget existing user ports live. MTU changes coordinate user, conduit, and CPU-port notifier state and can cascade across hardware bridges.

Study notes: read in functional slices rather than linearly: host address/VLAN sync, TX path, netdevice ops, tc offload, device creation, and notifier topology handling. This file is the operational center of DSA user-port behavior.

## `sources/bpf-next/net/dsa/user.h`
Purpose: declarations and small helpers for DSA user netdevices.

Important symbols/configuration: `struct dsa_user_priv` stores cached CPU-port `.xmit`, GRO cells, owning `dsa_port`, optional netpoll, and tc state list. Exports lifecycle, notifier, tagger, MTU, conduit-change, and VLAN-filtering management functions, plus inline accessors `dsa_user_to_port()` and `dsa_user_to_conduit()`.

Dependencies/integration: included by `user.c` and any DSA core code needing user-device helpers; pulls in bridge/VLAN/netpoll/GRO and DSA types.

Risks/study notes: the cached `xmit` pointer in `dsa_user_priv` is performance-sensitive and must track CPU-port/tagger changes via `dsa_user_setup_tagger()`.

## `sources/bpf-next/net/ethernet/Makefile`
Purpose: top-level make fragment for the generic Ethernet layer in this tree subset.

Important symbols/configuration: single build rule `obj-y += eth.o`, meaning the directory currently contributes only `eth.o` to the built-in kernel image.

Dependencies/integration: standard Kbuild syntax; this file anchors compilation of `net/ethernet/eth.o`.

Risks/study notes: no conditionals or module selection here, so it is purely declarative scaffolding.
