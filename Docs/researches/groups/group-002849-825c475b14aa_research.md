## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink.h`
- Purpose: wire-format ABI for Quantenna’s QLINK control plane between host driver and firmware/hardware. It defines protocol versioning, message headers, commands, responses, events, TLVs, and packed payload structs.
- Important symbols: `QLINK_PROTO_VER*`, `QLINK_ALIGN`, `QLINK_MSG_TYPE_*`, `struct qlink_cmd/resp/event`, large `enum qlink_cmd_type`, `enum qlink_event_type`, TLV IDs in `enum qlink_tlv_id`, and many `__packed` variable-tail structs (`payload[]`, `info[]`, `ies[]`).
- Dependencies: Linux wireless types from `<linux/ieee80211.h>` and kernel integer/endian macros; many fields mirror cfg80211/nl80211 concepts but are explicitly QLINK-local enums.
- Integration role: shared contract used by transport, command builders, parsers, and firmware. `struct qlink_tlv_hdr` plus `__struct_group`/`static_assert` makes TLV header layout ABI-sensitive.
- Risks: ABI drift is expensive here; enum reordering or struct layout changes break firmware compatibility. Many reserved bytes and variable-length tails require exact length/accounting. Packed structs can imply unaligned accesses if copied directly.
- Study notes: treat this as the protocol map. Follow specific command IDs such as `QLINK_CMD_START_AP`, `QLINK_CMD_CONNECT`, `QLINK_CMD_SCAN`, and matching event/response structs to understand runtime flows.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink_util.c`
- Purpose: translation helpers between QLINK ABI values and cfg80211/nl80211/kernel wireless structures.
- Important symbols: `qlink_iface_type_to_nl_mask`, `qlink_chan_width_mask_to_nl`, `qlink_chandef_q2cfg`, `qlink_chandef_cfg2q`, ACL/regulatory/channel flag converters, and `qtnf_utils_is_bit_set`.
- Dependencies: `<linux/nl80211.h>`, cfg80211 channel definitions, and QLINK enums/structs from `qlink.h`.
- Integration role: isolates representation mismatches so higher-level command/event code can stay closer to cfg80211 semantics.
- Risks: `qlink_chanwidth_to_nl` and `qlink_chanwidth_nl_to_qlink` return `-1` through unsigned/enum return types, so callers may silently carry invalid width values. `qlink_chandef_cfg2q` only fills a subset of `struct qlink_channel`; unused fields remain caller-owned. `qlink_utils_chflags_cfg2q` maps only part of the cfg80211 flag set.
- Study notes: these helpers document the intended correspondence between QLINK enums and nl80211, especially around channel width, DFS state, and regulatory rules.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qlink_util.h`
- Purpose: inline helpers and declarations for building/parsing QLINK TLVs and converting structures.
- Important symbols: `qtnf_cmd_skb_put_buffer`, `qtnf_cmd_skb_put_tlv_arr`, `qtnf_cmd_skb_put_tlv_u32`, iterator macro `qlink_for_each_tlv`, and validation macro `qlink_tlv_parsing_ok`.
- Dependencies: `sk_buff`, cfg80211, and QLINK ABI definitions.
- Integration role: low-level message assembly/parsing support used by command constructors and response/event decoders.
- Risks: `qtnf_cmd_skb_put_tlv_arr` rounds payload size up to `QLINK_ALIGN` but only copies `arr_len`, leaving padding bytes unspecified. TLV iteration trusts `len` fields plus caller-provided buffer bounds; malformed data still requires careful outer validation.
- Study notes: the iterator macro encodes the expected TLV packing rule: each TLV body is padded to 4-byte alignment, but `hdr->len` stores unpadded payload length.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/qtn_hw_ids.h`
- Purpose: Quantenna PCI vendor/device IDs, chip ID constants, firmware image names, and chip-ID extraction helper.
- Important symbols: `PCIE_VENDOR_ID_QUANTENNA`, `PCIE_DEVICE_ID_QSR`, chip IDs `TOPAZ/PEARL*`, firmware paths, `qtnf_chip_id_get()`.
- Dependencies: PCI IDs and MMIO `readl`.
- Integration role: platform identification and firmware selection glue for Quantenna bus/probe code.
- Risks: chip detection masks only `QTN_CHIP_ID_MASK`; anything outside listed revisions falls through to generic handling elsewhere.
- Study notes: this is small but central for matching hardware revision to firmware image and user-visible chip naming.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.c`
- Purpose: shared-memory IPC transport implementation with interrupt-driven RX and completion-based TX ACK handling.
- Important symbols: `qtnf_shm_ipc_init`, `qtnf_shm_ipc_send`, inbound/outbound IRQ handlers, `qtnf_shm_handle_new_data`, `waiting_for_ack`, `tx_completion`.
- Dependencies: MMIO accessors, workqueues, completions, memory barriers, and region layout from `shm_ipc_defs.h`.
- Integration role: moves raw control/data blobs over a fixed shared-memory window; RX invokes a callback, TX waits for peer ACK with timeout.
- Risks: single outstanding TX only, tracked by one `waiting_for_ack` bit/completion. RX work loops until flags clear, so a stuck peer could keep the worker hot. Timeout path clears local wait state but cannot recover peer state. Correctness depends on barrier ordering around `memcpy_toio`, `dma_wmb`, `wmb`, and flag writes.
- Study notes: the transport is minimal: write length/data, publish `NEW_DATA`, peer writes `ACK`; inbound side reads, calls callback, writes `ACK`, then raises the opposite interrupt callback.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc.h`
- Purpose: public interface and state container for the shared-memory IPC layer.
- Important symbols: callback structs `qtnf_shm_ipc_int` and `qtnf_shm_ipc_rx_callback`, direction enum, `struct qtnf_shm_ipc`, and `qtnf_shm_ipc_irq_handler()` inline wrapper.
- Dependencies: workqueues, completions, and region definitions from `shm_ipc_defs.h`.
- Integration role: packages transport state so bus code can embed one object per inbound/outbound region and dispatch interrupts generically.
- Risks: `waiting_for_ack` is only a `u8`; concurrency safety relies on `READ_ONCE/WRITE_ONCE` and protocol discipline rather than a heavier lock. `qtnf_shm_ipc_free` only completes waiters; it does not flush queued work.
- Study notes: outbound and inbound directions share one struct, with behavior selected by `irq_handler` during init.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/shm_ipc_defs.h`
- Purpose: fixed ABI for the shared-memory region layout and per-region flag semantics.
- Important symbols: `QTN_IPC_REG_HDR_SZ`, `QTN_IPC_REG_SZ`, `QTN_IPC_MAX_DATA_SZ`, flags `QTNF_SHM_IPC_NEW_DATA`/`ACK`, `struct qtnf_shm_ipc_region`.
- Dependencies: only kernel types/macros.
- Integration role: shared header between producer and consumer sides; `shm_ipc.c` uses compile-time assertions against these sizes.
- Risks: these constants are transport ABI. Any size/layout change must be mirrored by peer firmware. The `__packed` header is tiny, so endianness/unaligned access handling matters.
- Study notes: headroom is a 32-byte reserved area even though only `flags` and `data_len` are currently defined.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/switchdev.h`
- Purpose: tiny compatibility wrapper for marking skbs as already hardware-forwarded/flooded when switchdev is enabled.
- Important symbols: `qtnfmac_switch_mark_skb_flooded`.
- Dependencies: `CONFIG_NET_SWITCHDEV` and `struct sk_buff`.
- Integration role: lets upper code call one helper regardless of switchdev configuration.
- Risks: no-op when switchdev is disabled; callers must tolerate that semantic downgrade.
- Study notes: this is build-time feature gating, not logic-heavy code.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/trans.c`
- Purpose: QLINK control transport layer on top of bus TX/RX, handling synchronous command/response matching and asynchronous event queueing.
- Important symbols: `qtnf_trans_send_cmd_with_resp`, `qtnf_trans_signal_cmdresp`, `qtnf_trans_handle_rx_ctl_packet`, `event_queue`, `curr_cmd.seq_num`.
- Dependencies: SKBs, completions, spinlocks, bus TX hook `qtnf_bus_control_tx`, and QLINK message headers from `qlink.h`.
- Integration role: central dispatcher between raw received control packets and higher-level command/event machinery. It serializes one in-flight sync command through `bus->trans.curr_cmd`.
- Risks: only one synchronous command can be pending. Length/type checks are basic but correct; malformed packets are dropped. Timeout or signal interruption can leave late responses arriving and being logged as unexpected. Event queue overflow drops events.
- Study notes: response matching is purely by sequence number and current wait state; command ID is not rechecked in `qtnf_trans_signal_cmdresp`.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/trans.h`
- Purpose: transport-layer state definitions and public entry points for control packet handling.
- Important symbols: `QTNF_MAX_CMD_BUF_SIZE`, `QTNF_DEF_CMD_HROOM`, `struct qtnf_cmd_ctl_node`, `struct qtnf_qlink_transport`.
- Dependencies: completions, SKB queues, and QLINK headers.
- Integration role: shared declaration layer between bus/core code and `trans.c`.
- Risks: `qtnf_trans_send_next_cmd` is declared here but not shown in this subset; its contract is therefore opaque from the prompt.
- Study notes: the structure layout makes the single-command design explicit: one `resp_skb`, one sequence counter, one wait flag.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/util.c`
- Purpose: small local utilities for station-list bookkeeping and chip ID stringification.
- Important symbols: `qtnf_sta_list_*` helpers and `qtnf_chipid_to_string`.
- Dependencies: list/atomic helpers, Ethernet address helpers, Quantenna chip IDs, and core types like `struct qtnf_vif`.
- Integration role: supports per-VIF station tracking and human-readable hardware identification.
- Risks: no internal locking around station-list mutation/lookup is visible here, so callers must provide serialization. `qtnf_sta_list_lookup_index` is O(n). `generation` increments on add/delete and is presumably used elsewhere for change tracking.
- Study notes: list size is maintained separately with an atomic counter, but traversals still walk the list.

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/util.h`
- Purpose: declarations and tiny inline accessors for the Quantenna utility helpers.
- Important symbols: `qtnf_sta_list_size`, `qtnf_sta_list_empty`, plus station-list function prototypes.
- Dependencies: `core.h` for `struct qtnf_sta_list`, `struct qtnf_vif`, `struct qtnf_sta_node`.
- Integration role: light shared utility surface for the rest of the qtnfmac driver.
- Risks: the inlines expose raw list/atomic state and inherit the same caller-side locking assumptions as `util.c`.
- Study notes: `qtnf_sta_list_size()` uses `atomic_read`, so it is cheap but not a substitute for consistent traversal locking.

## `sources/bpf-next/drivers/net/wireless/ralink/Kconfig`
- Purpose: top-level Kconfig menu entry for Ralink wireless drivers.
- Important symbols/configuration: `config WLAN_VENDOR_RALINK`, default `y`, and inclusion of `rt2x00/Kconfig` under the vendor gate.
- Dependencies: Kconfig infrastructure only.
- Integration role: umbrella switch that exposes the Ralink driver family in menuconfig.
- Risks: none in code terms; selecting `N` only hides subordinate options rather than changing runtime logic directly.
- Study notes: all actual driver choice lives in the nested `rt2x00` Kconfig.

## `sources/bpf-next/drivers/net/wireless/ralink/Makefile`
- Purpose: build entry point for Ralink drivers.
- Important symbols/configuration: `obj-$(CONFIG_RT2X00) += rt2x00/`.
- Dependencies: kernel kbuild.
- Integration role: only descends into `rt2x00/` when the common Ralink driver family is enabled.
- Risks: none beyond standard kbuild gating.
- Study notes: this file confirms the subset here is entirely under the shared `RT2X00` family.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/Kconfig`
- Purpose: configuration graph for the rt2x00 Ralink driver stack, including common libraries and per-chip drivers.
- Important symbols/configuration: `menuconfig RT2X00`, chip-specific tristates (`RT2400PCI`, `RT2500PCI`, `RT61PCI`, `RT2800*`), library symbols (`RT2X00_LIB_*`, `RT2800_LIB*`), optional debugfs/debug output, and many `select` relationships.
- Dependencies: `MAC80211`, `HAS_DMA`, bus-specific deps (`PCI`, `USB`, `OF`, SoC symbols), firmware loader, LEDs, crypto, EEPROM_93CX6, CRC helpers.
- Integration role: wires chip drivers to shared support libraries and determines which common objects get built.
- Risks: heavy `select` usage can hide transitive feature enablement. Some options are marked experimental. `RT2X00_LIB_LEDS` defaults depend on built-in vs module combinations.
- Study notes: for this subset, `RT2400PCI` and `RT2500PCI` both depend on PCI and pull in `RT2X00_LIB_MMIO`, `RT2X00_LIB_PCI`, and EEPROM support.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/Makefile`
- Purpose: kbuild object composition for rt2x00 common libraries and chip-specific modules.
- Important symbols/configuration: `rt2x00lib-y` common object list, conditional additions for debugfs/crypto/firmware/LEDs, and module objects like `rt2400pci.o`, `rt2500pci.o`, `rt2800pci.o`.
- Dependencies: Kconfig symbols defined in the adjacent Kconfig.
- Integration role: maps logical library symbols to concrete object files; shared code is emitted as separate modules (`rt2x00lib`, `rt2x00mmio`, `rt2x00pci`, etc.) when configured modularly.
- Risks: build composition is highly config-sensitive; missing library symbols will remove functionality rather than causing compile-time errors inside leaf drivers.
- Study notes: `rt2400pci.c` and `rt2500pci.c` are leaf drivers layered on the common rt2x00 MMIO/PCI libraries.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2400pci.c`
- Purpose: full PCI/PCMCIA driver implementation for RT2460-class hardware using the rt2x00 framework.
- Important symbols: BBP/RF/EEPROM access helpers, config handlers (`config_filter/intf/erp/ant/channel/ps`), queue control, register/ring initialization, IRQ/tasklet pipeline, EEPROM validation/init, RF channel tables, `rt2400pci_ops`, and PCI probe table.
- Dependencies: rt2x00 core/MMIO/PCI layers, mac80211 ops, EEPROM 93cx6, extensive register/bitfield definitions from `rt2400pci.h`.
- Integration role: chip-specific backend plugged into generic rt2x00 interfaces through `struct rt2x00lib_ops`, `struct ieee80211_ops`, and `struct rt2x00_ops`.
- Risks: very register-programming heavy, with many magic constants and ordering constraints. BBP/RF accesses depend on busy polling and can fail. Queue ownership/descriptor writes rely on exact final write ordering. Interrupt masking/unmasking is tasklet-coordinated and easy to break. Hardware capability assumptions are encoded in EEPROM parsing and RF table selection.
- Study notes: good entry points are `rt2400pci_probe_hw()`, `rt2400pci_set_device_state()`, `rt2400pci_interrupt()`, and `rt2400pci_write_tx_desc()`. The code shows an older mac80211 driver model using tasklets and chip-specific PLCP programming.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2400pci.h`
- Purpose: hardware definition header for RT2400 PCI devices: register map, bitfields, EEPROM format, descriptor layout, RF IDs, and txpower conversion macros.
- Important symbols: CSR/TXCSR/RXCSR/BBPCSR/RFCSR field macros, EEPROM offsets and fields, descriptor word layouts, `RF2420/RF2421`, `DEFAULT_RSSI_OFFSET`, and `TXPOWER_FROM_DEV` / `TXPOWER_TO_DEV`.
- Dependencies: rt2x00 field macros such as `FIELD32/FIELD16/FIELD8`.
- Integration role: provides the ABI between driver code and device registers/descriptors; `rt2400pci.c` is essentially an interpreter of this header.
- Risks: several comments mention reversed txpower semantics unique to this chip; misuse will invert power handling. Descriptor/register fields are low-level and non-self-validating. Any mismatch with actual hardware docs is catastrophic.
- Study notes: the header is the quickest way to decode what `rt2400pci.c` is doing when it reads/writes magic numbers.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2500pci.c`
- Purpose: PCI/PCMCIA driver implementation for RT2560-family hardware, following the same rt2x00 backend pattern as RT2400 but with a richer RF set and descriptor/register model.
- Important symbols: BBP/RF/EEPROM helpers, per-feature config routines, ring/register init, IRQ/tasklets, EEPROM fallback/defaulting logic, multiple RF channel tables (`RF2522/2523/2524/2525/2525E/5222`), and `rt2500pci_ops`.
- Dependencies: rt2x00 core/MMIO/PCI, mac80211, EEPROM 93cx6, and `rt2500pci.h` register definitions referenced throughout.
- Integration role: chip-specific implementation selected by PCI ID `0x1814:0x0201`, exposing standard rt2x00/mac80211 hooks.
- Risks: same low-level fragility as RT2400, plus more RF variants and more EEPROM-derived behavior. `validate_eeprom()` silently synthesizes defaults when fields are `0xffff`, which improves survivability but can mask bad EEPROM contents. Probe sets `rssi_offset` from EEPROM and then later unconditionally to `DEFAULT_RSSI_OFFSET`, which is worth double-checking in full context because it appears to overwrite calibration-derived data.
- Study notes: compare against `rt2400pci.c` to separate framework boilerplate from RT2500-specific behavior. The RF table selection path in `rt2500pci_probe_hw_mode()` is a key hardware-capability branch.
