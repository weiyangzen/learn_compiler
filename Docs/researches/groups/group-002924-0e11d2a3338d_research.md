## `sources/bpf-next/drivers/net/xen-netback/interface.c`
- Purpose: netdevice-facing shell for Xen netback VIFs. It wires `net_device_ops`/`ethtool_ops`, allocates/registers `struct xenvif`, manages queue lifecycle, IRQ/NAPI enable/disable, carrier state, MTU/features, and stats aggregation.
- Important symbols: `xenvif_alloc()`, `xenvif_init_queue()`, `xenvif_connect_ctrl()/xenvif_connect_data()`, `xenvif_disconnect_*()`, `xenvif_start_xmit()`, `xenvif_select_queue()`, `xenvif_skb_zerocopy_prepare()/complete()`, `xenvif_stats[]`. Queue setup depends on grant-table page pools, per-queue kthreads, and Xen late-EOI IRQ handlers.
- Integration/risk/study notes: TX from the host stack is enqueued onto `queue->rx_queue` for guest delivery; frontend-to-host traffic is handled by NAPI polling via `xenvif_poll()` calling `xenvif_tx_action()`. Concurrency is central: `READ_ONCE(vif->num_queues)`, RCU-protected queue access, and stop ordering around `inflight_packets` avoid teardown deadlocks. Study with `netback.c`/`rx.c` to follow the actual data path after enqueue.

## `sources/bpf-next/drivers/net/xen-netback/netback.c`
- Purpose: core Xen netback backend datapath and module init. It defines module parameters, frontend-TX request ingestion, grant copy/map/unmap handling, zerocopy completion, multicast control, control-ring request handling, and module registration.
- Important symbols/config: module params `separate_tx_rx_irq`, `rx_drain_timeout_msecs`, `rx_stall_timeout_msecs`, `xenvif_max_queues`, `fatal_skb_slots`, `xenvif_hash_cache_size`, `provides_xdp_headroom`; datapath helpers `xenvif_tx_build_gops()`, `xenvif_tx_submit()`, `xenvif_tx_action()`, `xenvif_tx_dealloc_action()`, `xenvif_ctrl_action()`.
- Integration/risk/study notes: this is the backend receive path from guest to host stack; it assembles SKBs from frontend grant refs, optionally preserves GSO/hash metadata, then hands packets to `netif_receive_skb()`. Malformed frontend traffic can call `xenvif_fatal_tx_err()` and permanently disable the VIF. The code is heavily invariant-driven around `pending_ring`, grant handles, and callback chains; error paths are dense and worth tracing with `interface.c` teardown and `common.h` structure layouts.

## `sources/bpf-next/drivers/net/xen-netback/rx.c`
- Purpose: backend transmit-to-guest path. It manages the internal RX queue of SKBs awaiting frontend slots, copies packet data into frontend grants, emits extra-info slots, and runs the guest-RX kthread with stall/timeout handling.
- Important symbols: `xenvif_rx_queue_tail()/xenvif_rx_dequeue()`, `xenvif_rx_ring_slots_available()`, `xenvif_rx_skb()`, `xenvif_rx_copy_add()/flush()`, `xenvif_have_rx_work()`, `xenvif_kthread_guest_rx()`, `xenvif_queue_carrier_off()/on()`.
- Integration/risk/study notes: `interface.c:xenvif_start_xmit()` feeds this queue; `xenbus.c`/`interface.c` start the RX kthread. Behavior depends on `queue->rx_slots_needed`, packet expiry timestamps, and `stall_timeout`; a slow or non-responsive frontend can force carrier drop. Study the packet slot accounting carefully because GSO, XDP headroom, and hash metadata each consume extra ring entries.

## `sources/bpf-next/drivers/net/xen-netback/xenbus.c`
- Purpose: XenStore/Xenbus control plane for netback. It implements backend probe/remove, frontend state transitions, queue/ring discovery, feature negotiation, rate/multicast watches, hotplug coordination, and debugfs inspection hooks.
- Important symbols/config: `netback_probe()`, `frontend_changed()`, `set_backend_state()`, `connect()`, `connect_data_rings()`, `read_xenbus_vif_flags()`, `connect_ctrl_ring()`, watcher registration for `rate` and `request-multicast-control`, plus `CONFIG_DEBUG_FS` helpers exposing ring/NAPI state.
- Integration/risk/study notes: this file is the bridge between XenStore protocol and the runtime objects created in `interface.c`. Failure handling is complex: partially initialized queues are unwound by mixing `xenvif_disconnect_data()`, `xenvif_deinit_queue()`, and `xenvif_disconnect_ctrl()`. The backend assumes XenStore keys such as `request-rx-copy`, queue ring refs, split event channels, and optional control ring are coherent; malformed frontend config is treated as fatal.

## `sources/bpf-next/drivers/net/xen-netfront.c`
- Purpose: Xen virtual NIC frontend driver. It owns frontend queue/ring setup, grant management, NAPI RX/TX completion, Xenbus negotiation/reconnect, feature fixing, XDP support, and multi-queue operation.
- Important symbols/config: module params `xennet_max_queues` and `trusted`; queue state in `struct netfront_queue`; setup paths `talk_to_netback()`, `setup_netfront_*()`, `xennet_create_queues()`; fast paths `xennet_start_xmit()`, `xennet_poll()`, `xennet_tx_buf_gc()`; XDP hooks `xennet_xdp_set()`, `xennet_xdp_xmit()`, `xennet_run_xdp()`.
- Integration/risk/study notes: this is the peer of the netback files above. It negotiates feature flags via XenStore, shares grant-backed TX/RX rings, and optionally bounces TX data to zeroed pages when the backend is untrusted to avoid data leakage. Risks cluster around ring accounting, reconnect teardown, and XDP reconfiguration waits on backend state; the driver also relies on backend correctness for response counts and slot continuation semantics.

## `sources/bpf-next/drivers/nfc/Kconfig`
- Purpose: top-level Kconfig menu for NFC device drivers under `drivers/nfc`.
- Important symbols/config: directly defines `NFC_TRF7970A`, `NFC_MEI_PHY`, `NFC_SIM`, `NFC_PORT100`, and `NFC_VIRTUAL_NCI`, then includes vendor subtrees with `source` statements (`fdp`, `pn544`, `pn533`, `microread`, `nfcmrvl`, etc.).
- Integration/risk/study notes: this is the build-time entry point for the NFC driver set in this subset. Dependencies show expected subsystem layering: NCI/HCI/digital stacks, bus requirements, and optional MEI support. Module names are declared in help text and mirrored later in `Makefile`.

## `sources/bpf-next/drivers/nfc/Makefile`
- Purpose: build map from NFC Kconfig symbols to object files/subdirectories.
- Important symbols/config: `obj-$(CONFIG_NFC_...)` lines route core and bus-specific drivers to either a subdirectory (`fdp/`, `pn544/`, `nfcmrvl/`) or a single object (`mei_phy.o`, `nfcsim.o`, `port100.o`, `virtual_ncidev.o`).
- Integration/risk/study notes: this file encodes the final module/object composition for the directory. It shows `CONFIG_NFC_MEI_PHY` builds a shared transport object used by MEI-based NFC drivers, and that `CONFIG_NFC_MRVL` is a multi-object composite from its own subtree.

## `sources/bpf-next/drivers/nfc/fdp/Kconfig`
- Purpose: Kconfig for Intel Fields Peak (FDP) NFC drivers.
- Important symbols/config: `NFC_FDP` depends on `NFC_NCI` and selects `CRC_CCITT`; `NFC_FDP_I2C` depends on `NFC_FDP && I2C`.
- Integration/risk/study notes: the split shows a reusable NCI core plus an I2C transport module. Help text indicates module names `fdp` and `fdp_i2c`, matching `Makefile` composition.

## `sources/bpf-next/drivers/nfc/fdp/Makefile`
- Purpose: build rules for FDP NFC core and I2C transport.
- Important symbols/config: `fdp.o` is the core object; `fdp_i2c.o` is a composite built from `i2c.o`.
- Integration/risk/study notes: the layout matches the code split in `fdp.c` versus `i2c.c`; transport-specific glue stays minimal and depends on the exported probe/remove helpers in the core.

## `sources/bpf-next/drivers/nfc/fdp/fdp.c`
- Purpose: Intel Fields Peak NCI core driver. It wraps an NCI device, performs firmware version discovery, optional OTP/RAM patch download, proprietary vendor commands, clock/VSC programming, and NCI op response/notification handling.
- Important symbols/config: `struct fdp_nci_info`; firmware constants `FDP_OTP_PATCH_NAME`, `FDP_RAM_PATCH_NAME`; setup flow `fdp_nci_setup()` and `fdp_nci_post_setup()`; patch helpers `fdp_nci_patch_otp()/ram()`, `fdp_nci_send_patch()`; NCI op tables `fdp_core_ops[]`, `fdp_prop_ops[]`; exported `fdp_nci_probe()/remove()`.
- Integration/risk/study notes: the driver depends on NCI core services plus a transport-specific `nfc_phy_ops`. Firmware update is synchronous and waitqueue-driven; several waits ignore signal return values and assume patch/reset notifications arrive. Visible parsing risk: `NCI_PARAM_ID_OTP_LIMITED_VERSION` stores into `info->otp_version` rather than `limited_otp_version`, which looks like a likely field mix-up.

## `sources/bpf-next/drivers/nfc/fdp/fdp.h`
- Purpose: shared FDP transport/core header.
- Important symbols: `struct fdp_i2c_phy` carries I2C device, power GPIO, attached `nci_dev`, hard-fault state, and next-read-size framing state; declarations for `fdp_nci_probe()` and `fdp_nci_remove()`.
- Integration/risk/study notes: this header is the narrow ABI between `fdp.c` and `i2c.c`. It exposes only the transport struct and lifecycle helpers, keeping NCI internals private to the core.

## `sources/bpf-next/drivers/nfc/fdp/i2c.c`
- Purpose: I2C transport for the FDP NCI core. It provides power/reset handling, frame length/LRC wrapping, threaded IRQ receive, device-property parsing, and core probe/remove glue.
- Important symbols/config: frame constants `FDP_FRAME_HEADROOM`, `FDP_FRAME_TAILROOM`, `FDP_NCI_I2C_*`; phy ops `i2c_phy_ops`; RX/TX helpers `fdp_nci_i2c_add_len_lrc()`, `fdp_nci_i2c_read()`, `fdp_nci_i2c_write()`; ACPI GPIO mapping and device properties `clock-type`, `clock-freq`, `fw-vsc-cfg`.
- Integration/risk/study notes: this file instantiates `struct fdp_i2c_phy` and hands it to `fdp_nci_probe()`. Receive logic assumes a two-step length frame then payload frame and uses LRC to recover sync. Hard-fault handling is sticky once a transport error is detected, so later writes short-circuit.

## `sources/bpf-next/drivers/nfc/mei_phy.c`
- Purpose: reusable NFC transport over Intel MEI bus. It implements a simple MEI-framed command protocol for HCI-based NFC clients, including version/connect handshakes, send completion tracking, and RX callback plumbing.
- Important symbols: packed wire structs `mei_nfc_hdr`, `mei_nfc_cmd`, `mei_nfc_reply`; protocol commands `MEI_NFC_CMD_*`; helpers `mei_nfc_if_version()`, `mei_nfc_connect()`, `mei_nfc_send()`, `nfc_mei_rx_cb()`; exported `mei_phy_ops`, `nfc_mei_phy_alloc()`, `nfc_mei_phy_free()`.
- Integration/risk/study notes: MEI users such as `microread/mei.c` consume this as a generic PHY. The send path waits on `recv_req_id == req_id`, so command/ack ordering is part of the transport contract. The code mixes blocking `mei_cldev_recv()` handshakes during enable with callback-driven receive afterward; transport consumers should assume single outstanding request flow.

## `sources/bpf-next/drivers/nfc/mei_phy.h`
- Purpose: public header for the shared NFC-over-MEI PHY.
- Important symbols/config: `MEI_NFC_UUID`, `MEI_NFC_HEADER_SIZE`, `MEI_NFC_MAX_HCI_PAYLOAD`; `struct nfc_mei_phy` with waitqueue, request IDs, power state, and `hard_fault`; exported `mei_phy_ops` plus alloc/free helpers.
- Integration/risk/study notes: this is the small ABI surface used by MEI-backed NFC drivers. The struct comments document the transport assumptions clearly: request/response sequencing and sticky hardware fault state matter to upper layers.

## `sources/bpf-next/drivers/nfc/microread/Kconfig`
- Purpose: Kconfig for Inside Secure microread HCI drivers.
- Important symbols/config: `NFC_MICROREAD` core, `NFC_MICROREAD_I2C` depending on `NFC_HCI && I2C && NFC_SHDLC`, and `NFC_MICROREAD_MEI` depending on `NFC_HCI && NFC_MEI_PHY`.
- Integration/risk/study notes: the split mirrors the implementation: one common HCI core plus transport adapters. `select NFC_MICROREAD` on bus-specific configs means transport modules pull in the shared core automatically.

## `sources/bpf-next/drivers/nfc/microread/Makefile`
- Purpose: build rules for microread core plus I2C/MEI frontends.
- Important symbols/config: `microread.o` is core; `microread_i2c.o` and `microread_mei.o` are single-object transport modules from `i2c.o` and `mei.o`.
- Integration/risk/study notes: module composition is intentionally thin: transport objects depend on exported `microread_probe()/remove()` from the core and optionally on shared `mei_phy.o`.

## `sources/bpf-next/drivers/nfc/microread/i2c.c`
- Purpose: I2C transport for the microread HCI driver. It handles simple length+CRC framing, threaded IRQ RX, retry on standby wakeup, and core probe/remove hookup.
- Important symbols/config: framing constants `MICROREAD_I2C_FRAME_*`, `MICROREAD_I2C_LLC_*`; `struct microread_i2c_phy`; transport ops `microread_i2c_write()/read()`, IRQ thread `microread_i2c_irq_thread_fn()`, and `microread_probe()` invocation with `LLC_SHDLC_NAME`.
- Integration/risk/study notes: the transport feeds raw HCI frames to the generic microread core. A visible correctness risk is `microread_i2c_remove_len_crc()`: `skb_trim(skb, MICROREAD_I2C_FRAME_TAILROOM)` trims the skb to length 1, not “remove 1 byte”, which appears inconsistent with the stated PHY write contract that the skb must not be altered.

## `sources/bpf-next/drivers/nfc/microread/mei.c`
- Purpose: MEI transport adapter for the microread HCI core.
- Important symbols: `microread_mei_probe()` allocates a shared `nfc_mei_phy` and binds the microread core using `LLC_NOP_NAME`; `microread_mei_remove()` tears it down; MEI ID table matches `MEI_NFC_UUID`.
- Integration/risk/study notes: this is purely glue around `mei_phy_ops` and `microread_probe()`. All transport semantics, fault handling, and buffering come from `mei_phy.c`.

## `sources/bpf-next/drivers/nfc/microread/microread.c`
- Purpose: common HCI logic for Inside Secure microread chipsets. It defines proprietary gates/pipes/events/commands, translates polling and data exchange requests into HCI traffic, parses discovered targets, and handles target-mode/P2P events.
- Important symbols: large protocol constant tables; `microread_gates[]`; lifecycle `microread_probe()/remove()`; HCI ops `microread_open()`, `microread_hci_ready()`, `microread_start_poll()`, `microread_im_transceive()`, `microread_tm_send()`, `microread_event_received()`, plus async callback state in `struct microread_info`.
- Integration/risk/study notes: this is the protocol brain shared by I2C and MEI transports. It assumes at most one tracked async exchange via `async_cb_*` fields. Several parsers read fixed offsets from `skb->data` based on gate type with limited length validation, so malformed controller frames could stress bounds assumptions.

## `sources/bpf-next/drivers/nfc/microread/microread.h`
- Purpose: shared header for the microread core.
- Important symbols: `DRIVER_DESC`, `microread_probe()`, `microread_remove()`.
- Integration/risk/study notes: the API intentionally exposes only transport-binding entry points; the HCI/protocol tables remain private to `microread.c`.

## `sources/bpf-next/drivers/nfc/nfcmrvl/Kconfig`
- Purpose: Kconfig for Marvell NFC drivers.
- Important symbols/config: `NFC_MRVL` core plus bus-specific `NFC_MRVL_USB`, `NFC_MRVL_UART`, `NFC_MRVL_I2C`, `NFC_MRVL_SPI`; USB/UART depend on NCI stack variants, I2C/SPI depend on the core.
- Integration/risk/study notes: this shows a classic layered design: a common Marvell core with multiple transports. Help text ties supported products/stack expectations to each bus flavor.

## `sources/bpf-next/drivers/nfc/nfcmrvl/Makefile`
- Purpose: build rules for Marvell NFC drivers.
- Important symbols/config: `nfcmrvl-y += main.o fw_dnld.o` builds the core composite; `nfcmrvl_usb.o`, `nfcmrvl_uart.o`, `nfcmrvl_i2c.o`, and `nfcmrvl_spi.o` are transport composites.
- Integration/risk/study notes: even without the source bodies, this file shows firmware download is part of the common core, while bus-specific implementations are separate loadable modules gated by their own configs.
