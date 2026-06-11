## `sources/bpf-next/drivers/net/ethernet/broadcom/tg3.h`
- Purpose: primary hardware contract for the Broadcom `tg3` driver: PCI IDs, MMIO register map, mailbox layout, descriptor formats, SRAM/NVRAM/OTP layouts, PHY register definitions, firmware handshakes, and the driver’s core in-memory state structs.
- Key symbols/config: `TG3PCI_*` IDs and chip revisions; large register families like `MAC_*`, `HOSTCC_*`, `RDMAC_*`, `WDMAC_*`, `GRC_*`, `NVRAM_*`, `TG3_APE_*`; descriptor/ABI structs `tg3_tx_buffer_desc`, `tg3_rx_buffer_desc`, `tg3_ext_rx_buffer_desc`, `tg3_hw_status`, `tg3_hw_stats`; runtime state via `enum TG3_FLAGS`, `struct tg3_napi`, and `struct tg3`.
- Dependencies/integration: relies on kernel networking and PCI/DMA/PTP types visible in the struct fields (`struct net_device`, `struct pci_dev`, `struct napi_struct`, `struct sk_buff`, `dma_addr_t`, `struct ptp_clock_info`, `struct mii_bus`); intended to be shared by the `tg3` implementation as a strict software/hardware ABI.
- Risks/study notes: this file is generation-heavy and bit-accurate, so chip-specific aliases and reused bit values matter; several structs are endian-sensitive with `#ifdef __BIG_ENDIAN`; many behaviors are driven by cached flags in `tg3_flags`; study descriptor rings, mailbox indices, `GRC_MODE` send-ring mode comments, and APE/NVRAM handshakes first, since they define most control/data-plane interactions.

## `sources/bpf-next/drivers/net/ethernet/broadcom/unimac.h`
- Purpose: small register/bitfield header for a UniMAC block, defining control words for MAC enablement, speed selection, pause handling, EEE, frame tags, and FIFO status.
- Key symbols/config: `UMAC_CMD` with `CMD_TX_EN`, `CMD_RX_EN`, `CMD_SPEED_*`, loopback/promisc/padding bits; `UMAC_HD_BKP_CTRL`; `UMAC_EEE_CTRL` and timer/count registers; `UMAC_MAX_FRAME_LEN`, `UMAC_PAUSE_CTRL`, `UMAC_TX_FLUSH`.
- Dependencies/integration: header-only MMIO contract; expected to be consumed by a Broadcom MAC driver that programs these offsets against a mapped UniMAC register block.
- Risks/study notes: offsets are sparse and semantics are entirely bitfield-driven, so the implementation must supply reset ordering and speed/link policy; pay attention to mutually interacting bits like `CMD_TX_RX_EN`, `CMD_AUTO_CONFIG`, and EEE enable/clock-disabling fields.

## `sources/bpf-next/drivers/net/ethernet/brocade/Kconfig`
- Purpose: top-level Kconfig entry for Brocade/QLogic BR-series Ethernet drivers.
- Key symbols/config: `config NET_VENDOR_BROCADE` is a menu gate, defaults to `y`, depends on `PCI`, and pulls in `drivers/net/ethernet/brocade/bna/Kconfig`.
- Dependencies/integration: integrates the vendor subtree into the kernel config hierarchy; enabling it alone does not build a driver, it only exposes downstream BR-series options.
- Risks/study notes: no functional logic here, but this gate controls discoverability of the `BNA` driver config; default `y` means vendor submenu appears on PCI-capable builds unless explicitly disabled.

## `sources/bpf-next/drivers/net/ethernet/brocade/Makefile`
- Purpose: top-level make hook for the Brocade Ethernet subtree.
- Key symbols/config: `obj-$(CONFIG_BNA) += bna/`.
- Dependencies/integration: build inclusion is entirely driven by `CONFIG_BNA`; actual object composition is delegated to the `bna/` subdirectory.
- Risks/study notes: minimal, but this confirms there is only one visible BR-series driver in this subset.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/Kconfig`
- Purpose: Kconfig entry for the Brocade/QLogic `bna` 10Gb Ethernet driver.
- Key symbols/config: `config BNA` is `tristate`, depends on `PCI`, builds module `bna`, and advertises support for BR-series 1010/1020/1860 CEE-capable cards.
- Dependencies/integration: connects the driver into the kernel build/config system and controls whether the `bna` module or built-in objects are produced.
- Risks/study notes: support statement is narrow and hardware-specific; this symbol is the sole build switch consumed by the Brocade makefiles shown here.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/Makefile`
- Purpose: lists the compilation units that form the `bna` driver.
- Key symbols/config: `bna-objs := bnad.o bnad_ethtool.o bnad_debugfs.o bna_enet.o bna_tx_rx.o bfa_msgq.o bfa_ioc.o bfa_ioc_ct.o bfa_cee.o cna_fwimg.o`.
- Dependencies/integration: shows the driver is split into netdev-facing pieces (`bnad*`, `bna_*`) and shared control/firmware infrastructure (`bfa_*`, `cna_fwimg.o`).
- Risks/study notes: useful roadmap for code reading: `bfa_ioc.*` and `bfa_cee.*` are reusable control-plane layers, while `bnad`/`bna_enet` likely bind them to Linux netdev operations.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_cee.c`
- Purpose: firmware-facing CEE/LLDP/DCBX helper module for querying CEE attributes/stats and reacting to IOC failure notifications.
- Key symbols/config: formatting/endian helpers `bfa_cee_format_cee_cfg`, `bfa_cee_format_lldp_cfg`, `bfa_cee_stats_swap`; DMA sizing via `bfa_nw_cee_meminfo`; attachment and DMA setup via `bfa_nw_cee_attach` and `bfa_nw_cee_mem_claim`; command path `bfa_nw_cee_get_attr`; mailbox ISR `bfa_cee_isr`; IOC failure callback `bfa_cee_notify`.
- Dependencies/integration: depends on `bfa_cee.h`, `bfi_cna.h`, and `bfa_ioc.h`; registers a mailbox handler for `BFI_MC_CEE` and uses IOC mailbox/notify APIs, so it sits directly on top of the IOC transport layer.
- Risks/study notes: only one outstanding request per operation type is supported via `*_pending` booleans; failure handling is callback-based and opportunistic; endian normalization is selective for attributes and bulk for stats; visible public API only exposes get-attributes even though ISR paths also handle get-stats/reset-stats responses, implying other entry points may exist outside this subset.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_cee.h`
- Purpose: declarations for the CEE module state, callbacks, and public entry points.
- Key symbols/config: callback typedefs `bfa_cee_get_attr_cbfn_t`, `bfa_cee_get_stats_cbfn_t`, `bfa_cee_reset_stats_cbfn_t`; `struct bfa_cee_cbfn`; main module state `struct bfa_cee` with pending flags, DMA handles, IOC linkage, and mailbox command buffers.
- Dependencies/integration: includes `bfa_defs_cna.h` for CEE payload structs and `bfa_ioc.h` for DMA/IOC/mailbox types; this header is the bridge between consumers of CEE data and the IOC-backed implementation.
- Risks/study notes: state is mutable and assumes serialized callers; `struct bfa_cee` stores caller-owned `attr`/`stats` pointers for async completion, so lifetime matters; public declarations are narrower than the internal state suggests.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_cs.h`
- Purpose: common utility layer for state machines and wait-counter synchronization used throughout the Brocade stack.
- Key symbols/config: `BFA_SM_TABLE` generates state-function-to-enum lookup tables; `bfa_fsm_state_decl`, `bfa_fsm_set_state`, `bfa_fsm_send_event`, `bfa_fsm_cmp_state` implement the FSM pattern; `struct bfa_wc` plus `bfa_wc_init/up/down/wait` provide a generic completion counter.
- Dependencies/integration: includes `cna.h` and forward-declares many object/event pairs used by IOC, message queues, and Ethernet datapath objects; central infrastructure reused by `bfa_ioc.c` state machines.
- Risks/study notes: macro-heavy design hides control flow and can complicate debugging; `*_sm_to_state()` is a linear table walk; wait-counter helpers are not atomic and assume external serialization or single-threaded completion discipline.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs.h`
- Purpose: shared management/identity definitions for adapters, IOC attributes/states, manufacturing blocks, PCI classification, and flash partition metadata.
- Key symbols/config: `struct bfa_adapter_attr`, `struct bfa_ioc_attr`, `enum bfa_ioc_state`, `enum bfa_ioc_type`, `struct bfa_mfg_block`, `struct bfa_flash_part_attr`, `struct bfa_flash_attr`; capability masks `BFA_CM_*`; PCI helpers `bfa_asic_id_ct*`.
- Dependencies/integration: includes `cna.h`, `bfa_defs_status.h`, and `bfa_defs_mfg_comm.h`; these types are used by IOC control code, flash code, and any user-visible query/reporting paths.
- Risks/study notes: manufacturing/VPD data mixes fixed-size strings with explicitly big-endian numeric fields; many structs look ABI-like and should not be casually reordered; useful anchor for understanding what the firmware returns in IOC attribute DMA buffers.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs_cna.h`
- Purpose: CNA-specific data definitions for FC/Ethernet port statistics and CEE/LLDP/DCBX configuration/status payloads.
- Key symbols/config: `struct bfa_port_fc_stats`, `struct bfa_port_eth_stats`, `struct bfa_cee_lldp_cfg`, `struct bfa_cee_dcbx_cfg`, `struct bfa_cee_attr`, `struct bfa_cee_stats`; constants for LLDP string sizing and capability bitmaps.
- Dependencies/integration: builds on `bfa_defs.h`; consumed by the CEE module and likely by ioctl/ethtool-style reporting code elsewhere in the driver.
- Risks/study notes: several structs are `__packed`, so DMA/firmware layout compatibility is the priority; callers must perform endian fixes explicitly, as shown in `bfa_cee.c`; the DCBX fields are mostly bitmaps/priority arrays, so study them together with the format helpers.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs_mfg_comm.h`
- Purpose: manufacturing/VPD constants, card-type taxonomy, and helper macros shared across the Brocade stack.
- Key symbols/config: manufacturing versions and sizes, `enum` card types like `BFA_MFG_TYPE_CNA10P*` and `BFA_MFG_TYPE_PROWLER_*`, mezzanine detector `bfa_mfg_is_mezz`, GPIO-derived property macro `bfa_mfg_adapter_prop_init_gpio`, and packed `struct bfa_mfg_vpd`.
- Dependencies/integration: includes `bfa_defs.h` and relies on external `BFI_ADAPTER_*` macros from other headers; used when turning raw manufacturing/VPD data into adapter capabilities.
- Risks/study notes: `bfa_mfg_adapter_prop_init_gpio()` intentionally falls through from `CB_GPIO_TTV` into the two-port case; all VPD/manufacturing fields are effectively firmware/flash ABI, so lengths and tags are stability-sensitive.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs_status.h`
- Purpose: central status-code enumeration for Brocade driver and firmware-facing APIs.
- Key symbols/config: large `enum bfa_status` covering generic failures, IOC/flash errors, link/configuration issues, firmware mismatch, manufacturing/boot cases, and many IM/team/VLAN-specific statuses; `enum bfa_eproto_status` for protocol errors.
- Dependencies/integration: included broadly by higher-level definition headers and control modules; callback APIs in `bfa_ioc` and `bfa_cee` report these values directly.
- Risks/study notes: numeric stability likely matters for logs, firmware protocol, and user interfaces; preserve ordering/values if modifying; useful to group mentally into IOC, flash, link, and configuration domains when tracing failures.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_ioc.c`
- Purpose: core IOC control implementation for firmware lifecycle, firmware version validation/boot, mailbox transport, heartbeat monitoring, failure recovery, flash partition access, and asynchronous event fanout.
- Key symbols/config: dual FSMs for host IOC and PF/firmware control (`ioc_event`, `iocpf_event`, `ioc_sm_table`, `iocpf_sm_table`); hardware semaphore and boot helpers (`bfa_ioc_hw_sem_*`, `bfa_ioc_hwinit`, `bfa_ioc_boot`, `bfa_ioc_download_fw`); mailbox path (`bfa_ioc_mbox_send`, `bfa_nw_ioc_mbox_queue`, `bfa_nw_ioc_mbox_isr`); heartbeat/failure path (`bfa_nw_ioc_hb_check`, `bfa_ioc_recover`); flash transport (`bfa_flash_*`, `bfa_nw_flash_*`).
- Dependencies/integration: depends on `bfa_ioc.h`, `bfi_reg.h`, `bfa_defs.h`, ASIC-specific hwif backends, and firmware image providers (`bfa_cb_image_get_chunk/size`); it is the hub layer that modules like CEE and flash register against.
- Risks/study notes: behavior is timer- and state-machine-heavy, with multiple async paths that can converge on failure or disable; there are many busy-wait register polls and `BUG_ON`/`WARN_ON` sites; endian conversions are pervasive and occasionally stylistically odd; a productive reading path is attach/pci-init -> enable FSM -> getattr reply -> heartbeat monitor -> mailbox service -> failure/flash side paths.

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_ioc.h`
- Purpose: internal/public interface for the IOC subsystem, including hardware register mapping, mailbox abstractions, callback hooks, IOC state objects, hardware backend vtable, and flash helper APIs.
- Key symbols/config: `struct bfa_pcidev`, `struct bfa_dma`, `struct bfa_ioc_regs`, `struct bfa_mbox_cmd`, `struct bfa_ioc_mbox_mod`, `struct bfa_ioc_cbfn`, `struct bfa_ioc_notify`, `struct bfa_iocpf`, `struct bfa_ioc`, `struct bfa_ioc_hwif`, and `struct bfa_flash`; DMA address helpers `bfa_dma_be_addr_set` and `bfa_alen_set`.
- Dependencies/integration: includes `bfa_cs.h`, `bfi.h`, and `cna.h`; provides the shared contract consumed by `bfa_ioc.c`, higher-level modules like CEE/flash, and ASIC-specific IOC backends.
- Risks/study notes: many fields are exposed rather than encapsulated, so callers can easily depend on internals; `bfa_nw_ioc_mbox_queue()` explicitly assumes caller-side serialization; `bfa_ioc_notify_init` only fills callback fields and does not initialize list links; this header is the best map of who owns what in IOC state before diving into the implementation.
