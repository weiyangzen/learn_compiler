## `sources/bpf-next/drivers/firewire/init_ohci1394_dma.c`
- Purpose: very-early boot helper that scans PCI for OHCI-1394 controllers, maps BAR0 through a fixmap, resets/controllers them, waits for bus resets to settle, and enables physical DMA for remote debugging before the normal FireWire stack claims devices.
- Important symbols/config: `init_ohci1394_dma_early` is toggled by `early_param("ohci1394_dma", ...)`; `init_ohci1394_dma_on_all_controllers()` performs the raw PCI scan; `init_ohci1394_enable_physical_dma()` opens `PhyReqFilter{Hi,Lo}` and sets `PhyUpperBound` to `0xffff0000` (low 4 GiB).
- Dependencies: direct early-boot PCI config access via `read_pci_config()`/`early_pci_allowed()`, temporary MMIO mapping via `set_fixmap_nocache()`, and OHCI register definitions from `ohci.h`.
- Integration role: this is not the normal runtime driver path; it is a bootstrap path meant to leave hardware in a usable state until `drivers/firewire/ohci.c` and the rest of the stack take over.
- Risks/study notes: it intentionally enables wide-open physical DMA, so it is security-sensitive; it polls with fixed delays because interrupts are unavailable; it only scans buses `0..31` and assumes one OHCI controller per PCI device (`break` after first matching function), so discovery is intentionally minimal and early-boot-specific.

## `sources/bpf-next/drivers/firewire/net.c`
- Purpose: implements IP over IEEE 1394 (`RFC 2734` for IPv4 and `RFC 3146` for IPv6), exposing a Linux `net_device` on top of FireWire unicast FIFO writes and broadcast GASP traffic.
- Important symbols/config: `struct fwnet_device` holds card-wide state, FIFO handler, broadcast ISO receive state, and peer list; `struct fwnet_peer` tracks node/generation/speed/payload limits; `struct fwnet_partial_datagram` plus `fwnet_frag_*`/`fwnet_pd_*` implement RFC fragment reassembly; queue sizing is controlled by `FWNET_MAX_QUEUED_DATAGRAMS`, `FWNET_MAX_FRAGMENTS`, and `FWNET_TX_QUEUE_LEN`.
- Dependencies: Linux networking (`net_device`, `header_ops`, `ethtool_ops`, SKBs), FireWire core request/ISO APIs (`fw_send_request`, `fw_iso_context_*`, `fw_core_add_address_handler`), and FireWire bus matching through `struct fw_driver`.
- Integration role: `fwnet_probe()` creates or reuses one `net_device` per `fw_card`, registers descriptors advertising RFC2734/RFC3146 capability, tracks peers as FireWire units appear/disappear, and maps FireWire addressing/broadcast semantics into Ethernet-like network delivery.
- Risks/study notes: the fragmentation/reassembly path is subtle and lock-heavy; `fwnet_frag_new()` uses `list_entry()` on `next`/`prev` neighbors in ways that merit close review around list-head boundaries; `fwnet_tx()` returns `NETDEV_TX_OK` even on internal send failures and only bumps error stats; the file itself notes unresolved cleanup gaps for partially sent/received fragmented datagrams during topology changes.

## `sources/bpf-next/drivers/firewire/nosy-user.h`
- Purpose: user-visible ABI for the `nosy` snoop driver.
- Important symbols/config: IOCTLs are `NOSY_IOC_GET_STATS`, `NOSY_IOC_START`, `NOSY_IOC_STOP`, and `NOSY_IOC_FILTER`; `struct nosy_stats` reports total and lost packet counts.
- Dependencies: only UAPI-style kernel headers `linux/ioctl.h` and `linux/types.h`.
- Integration role: this header defines how userspace controls capture start/stop/filtering and interprets the packet stream returned by the misc char device implemented in `nosy.c`.
- Risks/study notes: packet layout is part of the ABI and explicitly mixes CPU-endian timestamp quadlets with little-endian packet/ack quadlets; any userspace parser must honor that exact format.

## `sources/bpf-next/drivers/firewire/nosy.c`
- Purpose: PCI driver for TI PCILynx controllers in snoop mode, exposing captured bus traffic through a `miscdevice` named `nosy`.
- Important symbols/config: `struct pcilynx` owns MMIO registers, DMA PCLs/buffer, client list, and misc device; `struct client` holds a per-open packet ring and `tcode_mask`; `packet_buffer_*()` implement a userspace-facing circular buffer; IRQ flow goes through `irq_handler()`, `packet_irq_handler()`, and `bus_reset_irq_handler()`.
- Dependencies: PCI enablement, coherent DMA allocation, MMIO register programming via constants from `nosy.h`, UAPI controls from `nosy-user.h`, and misc char-device plumbing.
- Integration role: `add_card()` initializes DMA receive programs, forces the link into snoop mode, registers shared IRQ handling, and publishes a userspace access point; `remove_card()` tears the device down and wakes blocked readers.
- Risks/study notes: capture correctness depends on chip-specific register/PCL programming; userspace-visible buffering is lossy by design (`lost_packet_count`); removal detection is signaled indirectly by unlinking the card from `card_list` and waking readers, so reader behavior depends on that lifecycle convention.

## `sources/bpf-next/drivers/firewire/nosy.h`
- Purpose: hardware register and DMA/PCL definitions for the TI PCILynx chipset used by `nosy.c`.
- Important symbols/config: MMIO offsets like `PCI_INT_STATUS`, `LINK_CONTROL`, `LINK_PHY`, `FIFO_SIZES`; DMA/PCL encodings like `PCL_CMD_RCV`, `PCL_LAST_BUFF`, `DMA_CHAN_CTRL_ENABLE`, and interrupt bits like `PCI_INT_DMA0_HLT`.
- Dependencies: none beyond preprocessor use; it is a pure constants header.
- Integration role: acts as the chip-specific contract that lets `nosy.c` build DMA programs, enable snoop mode, service interrupts, and touch PHY/link state.
- Risks/study notes: this is a raw hardware map with many magic values and no type/range checking; understanding `nosy.c` requires reading this header side by side with the PCILynx specification.

## `sources/bpf-next/drivers/firewire/ohci-serdes-test.c`
- Purpose: KUnit coverage for serialization/deserialization helpers defined in `ohci.h`.
- Important symbols/config: tests target `ohci1394_self_id_count_*`, `ohci1394_self_id_receive_q0_*`, `ohci1394_at_data_*`, and `ohci1394_it_data_*`; suite name is `firewire-ohci-serdes`.
- Dependencies: KUnit plus the inline helper API from `ohci.h`.
- Integration role: protects bitfield helper behavior used by the OHCI driver when composing DMA headers and decoding self-ID bookkeeping registers/buffers.
- Risks/study notes: coverage is narrow and vector-based; it validates representative encodings but not boundary values, invalid field widths, or all setter/getter combinations.

## `sources/bpf-next/drivers/firewire/ohci.c`
- Purpose: main PCI OHCI IEEE1394 host controller driver, implementing the `fw_card_driver` backend for async request/response traffic, bus-reset/self-ID handling, config ROM management, physical DMA gating, and isochronous TX/RX contexts.
- Important symbols/config: `struct fw_ohci` is the core per-controller state; DMA machinery is split into `ar_context` (async receive), generic `context` descriptor queues, `at_context` (async transmit), and `iso_context`; runtime knobs include module params `quirks` and `remote_dma`; quirk handling is centralized in `ohci_quirks[]` plus x86-specific detection for `QUIRK_REBOOT_BY_CYCLE_TIMER_READ`.
- Dependencies: FireWire core (`core.h`, `fw_card_*`, `fw_core_handle_*`), OHCI register/helper definitions from `ohci.h`, 2024 packet/PHY helper headers, PCI/MSI/PM runtime, DMA mapping, workqueues, threaded IRQs, and tracing (`trace/events/firewire*.h`).
- Integration role: `pci_probe()` allocates the controller, discovers supported async/iso contexts, installs IRQs, and registers with the FireWire core; `ohci_enable()` programs hardware and kicks off a bus reset; the `fw_card_driver` vtable exposes request/response send paths, CSR access, config-ROM updates, physical DMA enablement, and ISO context operations to upper layers.
- Risks/study notes: this file is concurrency-dense, mixing hard IRQ, threaded IRQ, workqueues, spinlocks, and a PHY mutex; self-ID handling intentionally stops and flushes AT contexts across resets; config ROM updates rely on bus-reset-time atomic hardware behavior plus a software workaround for endian issues; cycle-timer handling is full of hardware-specific defensive logic; `param_remote_dma` deliberately opens physical DMA access and should be treated as a high-risk debug feature.

## `sources/bpf-next/drivers/firewire/ohci.h`
- Purpose: central OHCI register map plus inline helpers for OHCI-specific DMA header formats and self-ID register/buffer decoding.
- Important symbols/config: register offsets/bitfields such as `OHCI1394_HCControl*`, `OHCI1394_LinkControl*`, interrupt event bits, and context base registers; helper families include `ohci1394_at_data_*`, `ohci1394_it_data_*`, `ohci1394_self_id_count_*`, and `ohci1394_self_id_receive_q0_*`.
- Dependencies: Linux integer/endian types; the AT/IT helpers operate on `__le32` arrays while self-ID helpers operate on host-endian `u32`.
- Integration role: shared contract between the driver (`ohci.c`), the early-DMA bootstrap path (`init_ohci1394_dma.c`), and KUnit tests.
- Risks/study notes: the helper APIs expose multiple data layouts that are easy to confuse with actual IEEE1394 wire headers; setters do not validate field width/range, so callers must ensure masked values are already sane.

## `sources/bpf-next/drivers/firewire/packet-header-definitions.h`
- Purpose: inline serializers/deserializers for IEEE1394 asynchronous packet headers and isochronous packet headers in their wire-format bit layout.
- Important symbols/config: async accessors for destination/source/tlabel/retry/tcode/rcode/offset/data length/extended tcode across `ASYNC_HEADER_QUADLET_COUNT`, plus isochronous accessors for data length/tag/channel/tcode/sy.
- Dependencies: only `linux/types.h`; this header operates on host-endian `u32` header quadlets, not DMA-specific `__le32` layouts.
- Integration role: used by `ohci.c` to interpret FireWire packet headers after DMA deserialization and by KUnit tests in `packet-serdes-test.c`.
- Risks/study notes: `ASYNC_HEADER_Q1_RCODE_SHIFT/MASK` are defined twice identically, which is harmless but noisy; like the OHCI helpers, these setters do no bounds checking and assume callers supply spec-valid field values.

## `sources/bpf-next/drivers/firewire/packet-serdes-test.c`
- Purpose: KUnit suite exercising the generic IEEE1394 packet-header helpers and PHY-packet helpers with known-good example encodings.
- Important symbols/config: helper wrappers serialize/deserialize common request/response shapes; tests cover async quadlet/block request/response, lock packets, isochronous headers, self-ID sequences, and PHY config packets; suite name is `firewire-packet-serdes`.
- Dependencies: KUnit, `linux/firewire-constants.h`, `packet-header-definitions.h`, and `phy-packet-definitions.h`.
- Integration role: regression coverage for the newer bitfield helper headers that `ohci.c` depends on for packet parsing/formatting.
- Risks/study notes: tests are mostly positive-path golden vectors; they do not stress enumerator failure paths, malformed self-ID sequences, or nonzero extended self-ID sequence values, so some helper bugs can slip through.

## `sources/bpf-next/drivers/firewire/phy-packet-definitions.h`
- Purpose: inline helper library for IEEE1394 PHY packet formats, especially `PHY_CONFIG` and `SELF_ID` packets and multi-quadlet self-ID sequences.
- Important symbols/config: `phy_packet_*` accessors for packet identifier/root/gap-count fields; `self_id_sequence_enumerator_next()` for walking grouped self-ID quadlets; `self_id_sequence_get_port_status()`/`set_port_status()` expose packed port-status fields.
- Dependencies: the header only includes `linux/types.h`, but also uses `ERR_PTR`, `ENODATA`, and `EPROTO`, so it relies on include-order context from its includers.
- Integration role: consumed by `ohci.c` for self-ID synthesis/parsing and by `packet-serdes-test.c` for vector validation.
- Risks/study notes: `phy_packet_self_id_extended_set_sequence()` appears wrong: it shifts by `SELF_ID_EXTENDED_SHIFT` instead of `SELF_ID_EXTENDED_SEQUENCE_SHIFT`, so nonzero sequence values would be encoded into the wrong bit positions; current tests only cover sequence `0`, so this bug would not be detected.
