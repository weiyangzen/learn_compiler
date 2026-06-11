## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.c`
- Purpose: full Linux netdev/switchdev driver for a DPAA2 `dpsw` object. It probes the MC object, creates one `net_device` per switch port, manages the CPU control interface, and translates bridge/VLAN/FDB/TC operations into MC firmware calls.
- Important symbols/configuration: `DPSW_MIN_VER_MAJOR/MINOR` gates supported firmware API; `DEFAULT_VLAN_ID` and pervasive VLAN-aware logic show the driver cannot operate VLAN-unaware; `dpaa2_switch_port_ops` exposes ndo hooks; `dpaa2_switch_probe()/remove()` and `dpaa2_switch_driver_init()/exit()` are the module lifecycle entry points.
- Dependencies: heavy use of the Management Complex APIs (`dpsw_*`, `fsl_mc_*`, `dpbp_*`), DPAA2 I/O portal helpers (`dpaa2_io_*`), switchdev/bridge notifier APIs, NAPI/workqueues, DMA/IOMMU mapping, and MAC endpoint helpers declared elsewhere (`dpaa2_mac_*`).
- Integration role: this file is the orchestration layer tying firmware objects to Linux networking. It owns port/FDB/filter-block allocation, per-port MAC attachment, RX/TX FD handling on the control interface, IRQ-driven link/endpoint changes, bridge join/leave flows, FDB offload notifications, and TC flower/matchall block binding through ACL tables.
- Risks/study notes: `dpaa2_switch_fdb_iterate()` drops callback errors and always returns `0` after `end:`; its `err_dump` path unmaps with `DMA_TO_DEVICE` after a `DMA_FROM_DEVICE` map; `dpaa2_switch_port_vlans_add()` repeats the same `dpsw_get_attributes()`/space check twice; `dpaa2_switch_prechangeupper_sanity_checks()` returns `0` after reporting the “VLAN uppers are present” error, which looks inconsistent with the other sanity failures; dynamic-FDB type checks use two differently named constants (`DPSW_FDB_ENTRY_DINAMIC` vs `DPSW_FDB_ENTRY_TYPE_DYNAMIC`), worth verifying against the visible ABI headers.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.h`
- Purpose: internal declarations for the DPAA2 switch driver, including driver-private structs, feature flags, RX/TX buffer sizing, and cross-file prototypes.
- Important symbols/configuration: VLAN state bits (`ETHSW_VLAN_*`), frame/headroom constants (`DPAA2_SWITCH_*`), ACL limits (`DPAA2_ETHSW_PORT_MAX_ACL_ENTRIES`), per-port state in `struct ethsw_port_priv`, global state in `struct ethsw_core`, and ACL/FDB bookkeeping structs.
- Dependencies: Linux netdev/bridge/switchdev headers, DPAA2 MC headers, `dpaa2-mac.h`, and `dpsw.h`. The header also declares the TC offload entry points implemented elsewhere.
- Integration role: this is the contract between `dpaa2-switch.c` and companion DPAA2 switch files. It defines how ports reference FDB domains and ACL blocks, how the control-interface FQs are represented, and how bridge/TC code discovers shared driver state.
- Risks/study notes: `dpaa2_switch_get_index()` assumes `ethsw->ports[i]` is non-NULL; `dpaa2_switch_supports_cpu_traffic()` hard-fails probe unless the MC object supports per-FDB flooding/broadcast and enough FDBs for per-port standalone mode; `dpaa2_switch_acl_tbl_is_full()` permanently reserves room for default trap rules, so ACL capacity is intentionally smaller than the raw table size.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-xsk.c`
- Purpose: AF_XDP zero-copy support for the DPAA2 Ethernet driver (`dpaa2-eth`), including XDP execution on XSK-backed buffers, dynamic buffer-pool reconfiguration, and XSK TX frame descriptor construction.
- Important symbols/configuration: `dpaa2_eth_setup_consume_func()` rewires RX consume callbacks per channel; `dpaa2_xsk_run_xdp()` runs the active XDP program and handles `PASS/TX/REDIRECT/DROP`; `dpaa2_xsk_enable_pool()/disable_pool()` swap a queue between regular page-backed RX and XSK zero-copy; `dpaa2_xsk_tx()` batches XSK TX descriptors into DPAA2 FDs.
- Dependencies: generic XDP/AF_XDP APIs (`bpf_prog_run_xdp`, `xdp_do_redirect`, `xsk_pool_*`, `xdp_rxq_info_*`), DPAA2 Ethernet helper routines from `dpaa2-eth.h`, and DPNI pool programming via `dpni_set_pools()`.
- Integration role: this file is the bridge between per-queue AF_XDP sockets and the underlying DPNI/DPBP datapath. It reallocates buffer pools per queue/bin, repoints RX handling to an XSK-aware fast path, and translates userspace TX descriptors into scatter-gather FDs acceptable to the hardware.
- Risks/study notes: visible queue-id bounds checks are absent; `dpaa2_xsk_disable_pool()` clears `ch` state but does not visibly compact `priv->bp[]` or decrement `priv->num_bps`, so repeated enable/disable cycles deserve verification; zero-copy is explicitly rejected on WRIOP versions below `3.0.0` and on DPNIs with more than 8 queues.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpkg.h`
- Purpose: declarative key-generator schema used to describe packet-field extraction rules for distribution, QoS, and flow-steering programming.
- Important symbols/configuration: `DPKG_NUM_OF_MASKS`, `DPKG_MAX_NUM_OF_EXTRACTS`, `enum dpkg_extract_type`, `enum dpkg_extract_from_hdr_type`, the large `NH_FLD_*` field-bit namespace, `enum net_prot`, and the payload structs `dpkg_extract` / `dpkg_profile_cfg`.
- Dependencies: only basic Linux types; this header is intended to be consumed by MC client code such as `dpni_prepare_key_cfg()`.
- Integration role: it provides the generic, firmware-facing description of classification keys that higher layers populate before `dpni.c` serializes them into the MC-specific DMA buffer format.
- Risks/study notes: this is effectively an ABI contract encoded in C constants, so field IDs, header indices, and mask counts must match firmware expectations exactly; the fixed-size arrays mean callers must police `num_extracts` and per-extract mask usage carefully.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpmac-cmd.h`
- Purpose: wire-format definitions for DPMAC Management Complex commands and responses.
- Important symbols/configuration: version macros (`DPMAC_VER_MAJOR/MINOR`, `DPMAC_CMD_*`), command IDs (`DPMAC_CMDID_*`), bitfield helpers (`dpmac_set_field`, `dpmac_get_field`), and the packed request/response structs such as `dpmac_cmd_set_link_state` and `dpmac_rsp_get_attributes`.
- Dependencies: Linux types plus generic MC command encoding helpers/macros included indirectly by users of this header.
- Integration role: `dpmac.c` uses these layouts verbatim when marshalling control-plane requests to firmware.
- Risks/study notes: this header is ABI-sensitive by construction; even minor layout or endianness drift would break MC interoperability. The presence of both base and v2 command encodings shows that command-version selection is part of the compatibility surface.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpmac.c`
- Purpose: thin MC client implementation for DPMAC objects.
- Important symbols/configuration: exported wrappers `dpmac_open/close/get_attributes/set_link_state/get_counter/get_api_version/set_protocol/get_statistics`; all functions follow the same pattern of building `struct fsl_mc_command`, filling command params, sending with `mc_send_command()`, then decoding little-endian responses.
- Dependencies: `linux/fsl/mc.h`, `dpmac.h`, `dpmac-cmd.h`, and generic MC helpers like `mc_encode_cmd_header()` and `mc_cmd_hdr_read_token()`.
- Integration role: this file isolates command marshalling from higher-level users such as the MAC/switch drivers, giving them a typed C API instead of raw MC command assembly.
- Risks/study notes: logic here is intentionally minimal, so the main study point is the command/response translation pattern. The manual field packing in `dpmac_set_link_state()` is the key example of how sub-byte MC flags are encoded.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpmac.h`
- Purpose: public software interface for DPMAC control and statistics.
- Important symbols/configuration: `enum dpmac_link_type`, `enum dpmac_eth_if`, `struct dpmac_attr`, link option/advertising bitmaps (`DPMAC_LINK_OPT_*`, `DPMAC_ADVERTISED_*`), `struct dpmac_link_state`, and the large `enum dpmac_counter_id`.
- Dependencies: only a forward declaration of `struct fsl_mc_io`; implementation details live in `dpmac.c` and `dpmac-cmd.h`.
- Integration role: this header is the stable API consumed by other DPAA2 components that need to query or drive MAC endpoints through the MC portal.
- Risks/study notes: the counter enum is part of the firmware-facing contract, so value stability matters. The header exposes a broad capability surface, but enforcement of sequencing and object state happens in callers or firmware, not here.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni-cmd.h`
- Purpose: MC wire-format definitions for DPNI control commands, responses, and DMA extension payloads.
- Important symbols/configuration: versioning macros (`DPNI_VER_MAJOR/MINOR`, `DPNI_CMD_V2/V3`), the large `DPNI_CMDID_*` namespace, bitfield helpers (`dpni_set_field`, `dpni_get_field`), queue/pool/IRQ/buffer-layout structs, and the DMA key-layout structs (`dpni_dist_extract`, `dpni_ext_set_rx_tc_dist`).
- Dependencies: `dpni.h` for public enums/limits and generic MC infrastructure for actual command transport.
- Integration role: `dpni.c` serializes all higher-level DPNI operations into these exact layouts; `dpni_prepare_key_cfg()` specifically targets `struct dpni_ext_set_rx_tc_dist`.
- Risks/study notes: this header is the most ABI-dense item in the set. Many commands are versioned individually, so compatibility bugs can come from choosing the wrong command ID even if the public API shape is unchanged.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni.c`
- Purpose: MC client implementation for DPNI objects, covering link control, pools, queues, buffer layout, offloads, VLAN/MAC filters, hashing/flow steering/QoS, congestion, statistics, and PTP single-step configuration.
- Important symbols/configuration: `dpni_prepare_key_cfg()` converts a generic `dpkg_profile_cfg` into the MC-specific 256-byte extract table; the rest of the file is a large family of typed wrappers around `mc_send_command()`, each encoding a specific `dpni-cmd.h` structure.
- Dependencies: `dpni.h`, `dpni-cmd.h`, `linux/fsl/mc.h`, and generic endian/MC helpers. It also depends conceptually on `dpkg.h` because key extraction rules originate there.
- Integration role: this file is the software boundary between Linux DPAA2 drivers and MC firmware for DPNI network-interface objects. The switch/XSK code in this work item consumes several of these APIs directly (`dpni_set_pools()`, stats, link state, queue setup, etc.).
- Risks/study notes: `dpni_prepare_key_cfg()` assumes the caller provided zeroed 256-byte DMA-able memory, so stale bytes are the caller’s problem; MAC addresses are manually reversed byte-by-byte on set/get, which is a recurring serialization convention to watch; `dpni_set_single_step_cfg()` writes offset/peer-delay/flags but does not visibly program `ptp_onestep_reg_base`, even though the public struct and getter expose it.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpni.h`
- Purpose: public API and data-model header for DPNI objects.
- Important symbols/configuration: capability flags (`DPNI_OPT_*`), pool association modes, IRQ constants, error handling enums/structs, buffer layout controls, queue and destination types, statistics union, link config/state structs, distribution/FS/QoS configuration structs, congestion/taildrop structs, and PTP single-step configuration.
- Dependencies: includes `dpkg.h` because classification keys are part of the public DPNI programming model.
- Integration role: this header defines the stable software contract consumed by DPAA2 Ethernet, switch, and AF_XDP code when they need to configure firmware-backed network interfaces.
- Risks/study notes: many APIs are documented as “allowed only when DPNI is disabled”, but the header only documents that rule; runtime enforcement is elsewhere. The header is also heavily firmware-semantic: queue destinations, flow IDs, key sizes, and congestion settings map closely to MC object behavior rather than generic netdev abstractions.
