## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil_types.h`
- Purpose: wire-format header for firmware iovars/ioctls; it defines the constant space and little-endian structs shared between host driver code and Broadcom firmware.
- Important symbols: scan/association types (`brcmf_scan_params_le`, `_v2`, `brcmf_escan_params_le`, `brcmf_bss_info_le`), P2P control structs (`brcmf_fil_p2p_if_le`, `brcmf_fil_af_params_le`), security material (`brcmf_wsec_key_le`, `brcmf_wsec_pmk_le`, PMKSA v1/v2/v3), wake/PNO/gscan structs, and many firmware bitfields (`BRCMF_WOWL_*`, `BRCMF_STA_*`, `BRCMF_ARP_OL_*`).
- Dependencies/integration: consumed by higher-level transport and cfg80211 code such as `p2p.c` and `fwil.c`; almost every field is `__le*` or fixed-size, so layout stability is part of the ABI.
- Risks/study notes: this file is mostly ABI, so version macros (`BRCMF_BSS_INFO_VERSION`, `BRCMF_SCAN_PARAMS_VERSION_V2`, PMKSA versions, gscan version) matter more than logic; watch for endian conversion, flexible-array sizing, and twin host/firmware struct variants like `brcmf_wsec_key` vs `brcmf_wsec_key_le`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.c`
- Purpose: implements the BDC firmware-signalling layer, where TLV headers inside data packets carry flow-control, tx-status, MAC descriptor, TIM, and AMPDU reorder metadata between host and firmware.
- Important symbols: TLV registry via `BRCMF_FWS_TLV_DEFLIST`, the per-packet control block `struct brcmf_skbuff_cb`, MAC state `struct brcmf_fws_mac_descriptor`, hanger bookkeeping for in-flight packets, and the main hooks `brcmf_fws_process_skb()`, `brcmf_fws_hdrpull()`, `brcmf_fws_bustxcomplete()`, `brcmf_fws_rxreorder()`.
- Dependencies/integration: sits directly on top of the proto/bus layer (`brcmf_proto_txdata`, `brcmf_proto_hdrpull`, bus txq helpers) and below cfg80211/netdev paths; attach registers firmware event handlers and interface add/remove hooks bind `brcmf_if` objects to FWS MAC descriptors.
- Risks: heavy async state with spinlock + workqueue + packet queues; correctness depends on hanger slot lifecycle, suppressed-packet reinsertion, credit return/borrowing, and txstatus interpretation. Any mismatch in tag fields or queue state can leak credits or double-free SKBs.
- Study notes: read it as a pipeline: attach/init -> interface descriptors -> enqueue (`process_skb`) -> dequeue worker/credit arbitration -> txstatus TLVs -> cleanup/reorder. The debugfs stats block is useful for understanding failure modes.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.h`
- Purpose: public API for the firmware-signalling subsystem and the FIFO numbering shared with firmware.
- Important symbols: `enum brcmf_fws_fifo` defines AC/BCMC/ATIM ordering; exported entry points cover attach/detach, skb queueing, header pull, tx processing, reorder handling, and bus-flow notifications.
- Dependencies/integration: consumers include core/proto/bus code; the header is intentionally thin and leaves most data structures opaque through `struct brcmf_fws_info *`.
- Risks/study notes: the FIFO numeric order is not cosmetic, since queue arrays and credit maps in `fwsignal.c` index directly by it; this header also assumes surrounding includes provide forward declarations for types like `struct sk_buff`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.c`
- Purpose: firmware-vendor dispatch layer; it maps a bus-selected firmware vendor enum to a vendor-specific ops table and, in modular builds, loads/unloads the matching vendor module.
- Important symbols: `struct brcmf_fwvid_entry`, global `fwvid_list[]`, attach/detach helpers, and the exported registration APIs `brcmf_fwvid_register_vendor()` / `brcmf_fwvid_unregister_vendor()`.
- Dependencies/integration: depends on vendor op providers from `wcc/vops.h`, `cyw/vops.h`, and `bca/vops.h`; `brcmf_pub->vops` becomes the indirection point used by the rest of the driver.
- Risks: module mode has subtle lock/completion choreography around `request_module()` and `complete_all()`, plus forced `brcmf_bus_remove()` on unregister for all active devices of that vendor. Built-in mode bypasses all of that and binds ops statically.
- Study notes: there are effectively two implementations in one file, split by `IS_MODULE(CONFIG_BRCMFMAC)`. Trace attach first, then compare register/unregister behavior to understand hot-unplug semantics.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.h`
- Purpose: declares the vendor-ops surface and provides inline wrappers used by the core driver.
- Important symbols: `struct brcmf_fwvid_ops` callback set for feature attach, SAE password handling, event activation/registration, and cfg80211 op customization; wrappers normalize unsupported hooks to `-EOPNOTSUPP` or `-EIO`.
- Dependencies/integration: ties vendor-specific firmware behavior into generic code through `drvr->vops`; includes `firmware.h` and `cfg80211.h` because the callbacks expose those types.
- Risks: `brcmf_fwvid_feat_attach()` dereferences `ifp->drvr->vops` before checking it, unlike the other wrappers; callers therefore need `vops` to be initialized already.
- Study notes: this header shows exactly which behavior varies by firmware vendor in this subset.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.c`
- Purpose: implements the MSGBUF transport/protocol variant: control messages, DMA-backed tx/rx buffer posting, flow-ring creation/deletion, ioctl exchange, tx completion, and event/rx dispatch.
- Important symbols: message header structs (`msgbuf_*`), `struct brcmf_msgbuf`, pktid alloc/free helpers, lazy flowring creation (`brcmf_msgbuf_flowring_create()`), tx worker (`brcmf_msgbuf_txflow_worker()`), rx dispatcher (`brcmf_msgbuf_process_rx()`), and attach/detach entry points.
- Dependencies/integration: plugs into `drvr->proto` by installing `query_dcmd`, `set_dcmd`, `tx_queue_data`, address-mode, peer-management, and debugfs hooks; relies on `commonring`, `flowring`, DMA mapping, and bus-provided ring arrays.
- Risks: this is ABI-heavy and asynchronous. Request-id conventions differ by path (`pktid`, `pktid + 1`, special ioctl ID), so firmware/host mismatch would corrupt lifecycle tracking. DMA map/unmap and pktid reuse must stay exact. `brcmf_msgbuf_hdrpull()` and `brcmf_msgbuf_rxreorder()` are stubs here, so any BDC/FWS behavior is intentionally absent on this transport.
- Study notes: study in layers: pktid allocator -> control ioctl path -> flowring creation/work queue -> tx posting -> completion handling -> rx buffer refill policy. The constants in `msgbuf.h` explain the ring sizes this code assumes.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.h`
- Purpose: configuration header for the MSGBUF transport, exposing ring depths, item sizes, buffer-address ABI, and attach/rx-trigger APIs.
- Important symbols: `BRCMF_H2D_*` / `BRCMF_D2H_*` ring constants, `struct msgbuf_buf_addr`, and the transport entry points under `CONFIG_BRCMFMAC_PROTO_MSGBUF`.
- Dependencies/integration: shared by `msgbuf.c` and bus/proto setup code; the numeric item sizes are firmware-facing layout contracts, not tuning hints.
- Risks/study notes: version-specific size constants (`*_PRE_V7`) exist even though this subset does not show the selection logic; if the wrong size is chosen elsewhere, the entire ring protocol breaks. When the config is disabled, attach/detach collapse to no-ops.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.c`
- Purpose: parses device-tree data into `brcmf_mp_device` settings: board identity, antenna SKU, calibration blob, country-code mapping, MAC address, SDIO drive strength, OOB IRQ, and optional LPO clock.
- Important symbols: `brcmf_of_get_country_codes()` parses `brcm,ccode-map` / `brcm,ccode-map-trivial`; `brcmf_of_probe()` handles generic DT properties plus SDIO-specific IRQ setup.
- Dependencies/integration: runs during device bring-up before firmware selection/init; depends on OF helpers, clock framework, and driver-side platform-data structs from `common.h`.
- Risks: many properties are treated as optional and failures are intentionally softened to keep probe moving; country-code parsing depends on exact `XX-YY-N` string formatting, and SDIO IRQ setup only happens when an interrupt is present and the bus type matches.
- Study notes: the function has two scopes mixed together: board metadata parsed for any matching device node, and legacy-compatible wireless-specific parsing gated by `brcm,bcm4329-fmac`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.h`
- Purpose: compile-time wrapper around the DT probe helper.
- Important symbols: `brcmf_of_probe()` declaration when `CONFIG_OF` is enabled, and a stub returning `0` otherwise.
- Dependencies/integration: lets callers stay unconditional while the build toggles DT support.
- Risks/study notes: the stub means non-DT builds silently skip all platform parsing; useful when tracing why board metadata is absent.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.c`
- Purpose: cfg80211-facing Wi-Fi Direct implementation: discovery enable/disable, P2P-specific scanning, remain-on-channel/listen, action-frame tx/rx, common-channel search, and dynamic creation/removal of P2P device/GO/client interfaces.
- Important symbols: local wire structs (`brcmf_p2p_disc_st_le`, `brcmf_p2p_scan_le`, P2P action frame layouts), discovery helpers (`brcmf_p2p_enable_discovery`, `brcmf_p2p_escan`), AF workflow (`brcmf_p2p_send_action_frame`, `brcmf_p2p_tx_action_frame`, `brcmf_p2p_af_searching_channel`), and vif lifecycle (`brcmf_p2p_create_p2pdev`, `brcmf_p2p_add_vif`, `brcmf_p2p_del_vif`).
- Dependencies/integration: heavily coupled to `fwil_types.h` structures and firmware iovars (`p2p_disc`, `p2p_state`, `p2p_scan`, `actframe`, `p2p_ifadd`, `p2p_ifupd`, `p2p_ifdel`), while surfacing events upward through cfg80211 management notifications and remain-on-channel callbacks.
- Risks: this is a large firmware-backed state machine using status bits, completions, work items, scan aborts, dwell-time heuristics, and collision handling for GO negotiation. Race-prone areas are action-frame retry/listen sequencing, concurrent vif creation/removal, and the multiple paths that clear or depend on `BRCMF_P2P_STATUS_*` bits.
- Study notes: the clearest reading order is discovery setup -> scan prep -> remain-on-channel -> action-frame send/response flow -> vif creation/removal. The code distinguishes public P2P AF, native P2P AF, and GAS frames because each drives different dwell/search behavior.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.h`
- Purpose: public state and API definition for the P2P subsystem.
- Important symbols: BSS slot model (`enum p2p_bss_type`, `struct p2p_bss`), status-bit namespace (`enum brcmf_p2p_status`), channel-search helper state (`struct afx_hdl`), and the main runtime container `struct brcmf_p2p_info`.
- Dependencies/integration: used by cfg80211/core code to track P2P device, connection interfaces, action-frame workflow, and remain-on-channel state.
- Risks/study notes: `status` is a raw bitset shared across many async paths in `p2p.c`, so understanding bit meaning is mandatory before following the control flow. This header is the best index for the subsystem’s state machine.
