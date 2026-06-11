## `sources/bpf-next/drivers/net/usb/ax88179_178a.c`

Purpose: usbnet-based driver for ASIX AX88179/178A-class USB Ethernet adapters, including suspend/resume, EEPROM/efuse access, PHY/MII management, checksum offload, EEE, WoL, link tuning, and device-specific RX/TX framing.

Important symbols/configuration: `struct ax88179_data` carries EEE/WoL/PM/disconnect state; register map and bitfields dominate the file (`AX_*`, `GMII_*`); `AX88179_BULKIN_SIZE[]` tunes RX bulk queues by USB/link speed; `ax88179_read_cmd`/`write_cmd` wrap vendor control transfers with PM-aware variants and endian conversion; `ax88179_rx_fixup` parses bundled RX packets with metadata trailers; `ax88179_tx_fixup` prepends 8-byte TX headers and GSO metadata; `ax88179_reset`, `ax88179_link_reset`, and `ax88179_led_setting` do most hardware bring-up.

Dependencies: Linux `usbnet`, MII/MDIO helpers, ethtool EEE/WoL APIs, USB vendor control messaging, PHY MMD indirect access, multicast CRC hashing, and link state helpers like `usbnet_link_change()`.

Integration role: fills `driver_info` for many vendor/product IDs, installs custom `net_device_ops` and `ethtool_ops`, binds through `usbnet_probe`, and relies on usbnet core for queueing while overriding framing, link, reset, and power behavior.

Risks: heavy dependence on undocumented register sequences and magic values; EEPROM/efuse/LED logic is timing-sensitive; RX fixup assumes current firmware metadata layout; PM/disconnect races are handled but still delicate; EEE enablement can fail depending on partner capabilities; some paths ignore intermediate command failures and keep going.

Study notes: trace `ax88179_bind()` -> `ax88179_reset()` -> `ax88179_link_reset()` first; then study RX/TX framing paths; then ethtool EEPROM/EEE/WoL code; finally review suspend/resume and the large USB ID table as a pure integration map.

## `sources/bpf-next/drivers/net/usb/catc.c`

Purpose: standalone USB Ethernet driver for CATC EL1210A/Belkin F5U011-era adapters, with its own URB orchestration instead of usbnet.

Important symbols/configuration: `struct catc` owns double-buffered TX, RX/IRQ/control URBs, async control queue, multicast hash, periodic stats timer, and an `is_f5u011` compatibility switch; `catc_ctrl_async()` and `catc_ctrl_done()` implement a small ring-buffered async control plane; `catc_rx_done()` parses either burst-packed packets or single-packet F5U011 receives; `catc_irq_done()` drives link updates and RX scheduling; `catc_set_multicast_list()` programs either CATC or F5U011-specific multicast/filter state.

Dependencies: raw USB bulk/int/control URBs, netdevice core, ethtool, CRC-based multicast filtering, timers, and atomic/spinlock synchronization.

Integration role: registers a conventional `usb_driver`, allocates an `etherdev`, verifies endpoint layout, initializes hardware/registers directly in `catc_probe()`, and exposes only a small ethtool surface.

Risks: homegrown control queue drops oldest entries when full; RX/TX buffering uses fixed-size arrays and device-specific 64-byte alignment assumptions; F5U011 and non-F5U011 behavior diverge throughout; stats are reconstructed from periodic register polling, so missed control traffic can skew counters.

Study notes: read `catc_probe()` for hardware setup split by `is_f5u011`; then `catc_ctrl_*` for the driver’s command model; then `catc_rx_done()`/`catc_start_xmit()` for framing and batching rules.

## `sources/bpf-next/drivers/net/usb/cdc-phonet.c`

Purpose: USB CDC Phonet host driver exposing a Phonet network interface instead of Ethernet.

Important symbols/configuration: `struct usbpn_dev` tracks control/data interfaces, bulk pipes, RX URB ring, TX queue depth, and fragmented RX state in `rx_skb`; `usbpn_setup()` configures a point-to-point `ARPHRD_PHONET` netdev with 1-byte hardware address `PN_MEDIA_USB`; `usbpn_probe()` parses CDC headers and validates a union descriptor plus “Phonet magic”; `usbpn_open()` allocates `rxq_size` URBs and switches the data interface to the active altsetting.

Dependencies: CDC descriptor parsing, Phonet core (`phonet_header_ops`, `ETH_P_PHONET`, `if_phonet` ioctl types), USB bulk URBs, page-frag-backed skb assembly.

Integration role: claims both control and data interfaces, forces inactive altsetting until interface up, and maps USB bulk transfers directly onto Phonet packets.

Risks: RX completion builds multi-frag skb chains and drops if fragment count exceeds `MAX_SKB_FRAGS`; control/data interface ownership is sensitive during disconnect; TX queue accounting is manual; driver assumes exactly two altsettings and a specific endpoint count pattern.

Study notes: the main protocol distinction is that TX/RX payloads are native Phonet, not Ethernet; inspect `rx_complete()` carefully for fragment accumulation and end-of-message detection via short bulk transfer.

## `sources/bpf-next/drivers/net/usb/cdc_eem.c`

Purpose: usbnet framing driver for CDC EEM devices, converting between USB EEM bundles/commands and Ethernet frames.

Important symbols/configuration: `EEM_HEAD` is the 2-byte framing header; `eem_tx_fixup()` appends CRC/FCS, prepends EEM headers, and adds a zero-length EEM packet when needed to avoid problematic USB padding; `eem_rx_fixup()` iterates through bundled EEM items, distinguishing data vs link commands via header bit 15; `eem_linkcmd()` sends EEM link-command replies, especially mandatory echo responses.

Dependencies: usbnet framework, CRC32 helpers, CDC EEM spec semantics, skb cloning/expansion.

Integration role: minimal `driver_info` binding on CDC EEM interface class/subclass/protocol; usbnet handles transport while this file provides framing logic only.

Risks: RX path intentionally consumes command-only bundles in ways usbnet may count as RX errors; correctness depends on CRC interpretation bit `BIT(14)` and command parsing; malformed length fields abort processing early.

Study notes: this file is small but protocol-dense; read the comment blocks in `eem_tx_fixup()` and `eem_rx_fixup()` as the effective ABI description.

## `sources/bpf-next/drivers/net/usb/cdc_ether.c`

Purpose: generic CDC Ethernet/MDLM/RNDIS-adjacent binding layer for usbnet devices using CDC descriptors, plus large blacklist/whitelist matching.

Important symbols/configuration: `usbnet_generic_cdc_bind()` parses CDC headers, resolves control/data interfaces, applies RNDIS/ActiveSync/Wireless/Novatel heuristics, claims the data interface, discovers endpoints, and overrides ethtool ops; `usbnet_cdc_update_filter()` sends `USB_CDC_SET_ETHERNET_PACKET_FILTER`; `usbnet_cdc_status()` handles `NETWORK_CONNECTION` and `SPEED_CHANGE` notifications; ZTE quirks are split into `usbnet_cdc_zte_bind`, `usbnet_cdc_zte_rx_fixup`, and `usbnet_cdc_zte_status`.

Dependencies: usbnet core, CDC parsing structures, USB class control transfers, optional RNDIS-related class-code detection guarded by `CONFIG_USB_NET_RNDIS_HOST`.

Integration role: provides exported helper functions reused by other drivers and also registers the generic `cdc_ether` usbnet driver; the ID table is as important as the code because it routes many devices away from this driver toward specialized ones.

Risks: descriptor parsing is intentionally permissive to tolerate broken firmware, so matching logic is quirk-heavy; wrong interface claims or bad fallback on malformed unions can misbind devices; blacklist ordering in `products[]` is crucial.

Study notes: separate “library” functions (`usbnet_generic_cdc_bind`, `usbnet_cdc_unbind`, `usbnet_cdc_status`) from the actual driver table; most maintenance risk sits in descriptor quirks and match ordering, not packet framing.

## `sources/bpf-next/drivers/net/usb/cdc_mbim.c`

Purpose: MBIM-over-usbnet driver layered on `cdc_ncm`, adding MBIM session/VLAN mapping, WDM control subdriver registration, and MBIM-specific RX/TX transformations.

Important symbols/configuration: `struct cdc_mbim_state` stores `cdc_ncm_ctx`, PM reference count, subdriver, and flags like `FLAG_IPS0_VLAN`; `cdc_mbim_bind()` optionally switches the control altsetting, then calls `cdc_ncm_bind_common()` and registers a `cdc-wdm` subdriver for MBIM control messaging; `cdc_mbim_tx_fixup()` maps VLAN tags to MBIM IPS/DSS session signatures; `cdc_mbim_rx_fixup()` walks NCM NDP tables and reconstructs Ethernet-like skbs with synthetic headers and VLAN tags; `MBIM_IPS0_VID` reserves VLAN 4094 for tagged IP session 0.

Dependencies: `cdc_ncm`, `cdc-wdm`, IPv4/IPv6 helpers, VLAN acceleration, neighbor discovery for manual NA replies when `IFF_NOARP` is set, USB autosuspend coordination.

Integration role: supplies several `driver_info` variants for quirks such as default ZLP sending, NDP-at-end, and altsetting-toggle avoidance; integrates control plane and data plane under one usbnet-facing netdev.

Risks: session mapping drops unsupported VLAN ranges by design; PM handling merges usbnet and subdriver requests via a counter and ignores `rv` on return path; RX parser trusts NCM verification helpers and adds MBIM-specific signature interpretation; the `IFF_NOARP` workaround for IPv6 ND is subtle and easy to regress.

Study notes: understand this as “NCM payload engine plus MBIM multiplexing policy”; read `cdc_mbim_tx_fixup()` and `cdc_mbim_process_dgram()` together to see the session-to-VLAN ABI.

## `sources/bpf-next/drivers/net/usb/cdc_ncm.c`

Purpose: full CDC NCM usbnet driver and common library for NCM/MBIM framing, NTB parameter negotiation, coalesced TX assembly, RX NTB parsing, sysfs tuning, and statistics.

Important symbols/configuration: `prefer_mbim` module param affects dual NCM/MBIM function altsetting choice; `struct cdc_ncm_ctx` is the central runtime state (stored in `dev->data[0]`); sysfs attributes expose `min_tx_pkt`, `rx_max`, `tx_max`, `tx_timer_usecs`, `ndp_to_end`, and device NTB parameters; `cdc_ncm_bind_common()` claims interfaces, parses descriptors, initializes NCM state, toggles altsettings, negotiates NTB format/size, and installs custom ops; `cdc_ncm_fill_tx_frame()` is the main NTB builder with timer-driven coalescing and delayed NDP support; `cdc_ncm_rx_fixup()` parses NTH/NDP/DPE tables and returns individual skbs.

Dependencies: usbnet, CDC/NCM descriptors, hrtimer + tasklet for deferred TX flush, ethtool stats, sysfs, MBIM-aware helpers, exported symbols reused by `cdc_mbim`.

Integration role: both standalone driver (`cdc_ncm_driver`) and shared implementation layer; multiple `driver_info` variants encode quirks such as ZLP, Apple tethering/private interfaces, WWAN classification, and no-ARP behavior.

Risks: complex state machine around TX buffering, low-memory fallback, timer restarts, and delayed NDP placement; heavy reliance on descriptor values with sanitization but still plenty of edge cases; `dev->data[0]` type-punning is fragile; RX verification guards are critical because malformed NTBs can otherwise walk out-of-bounds.

Study notes: learn in three passes: `cdc_ncm_bind_common()` for setup, `cdc_ncm_fill_tx_frame()` for TX aggregation, `cdc_ncm_rx_verify_*` + `cdc_ncm_rx_fixup()` for RX parsing. The sysfs knobs are not cosmetic; they materially change transfer sizing and flush behavior.

## `sources/bpf-next/drivers/net/usb/cdc_subset.c`

Purpose: generic usbnet driver for very simple “CDC subset” or host-to-host USB networking links with minimal control semantics and often random/local MAC usage.

Important symbols/configuration: compile-time `CONFIG_USB_*` blocks selectively include hardware-specific `driver_info` records; only a few devices have custom behavior, notably `m5632_recover()` for ALi M5632 reset recovery and `always_connected()` for PDA-like devices; `products[]` is largely a config-gated mapping from VID/PID to one of several minimal `driver_info` templates.

Dependencies: usbnet core only; no custom RX/TX framing here beyond usbnet defaults.

Integration role: acts as a catch-all for simple bulk-packet networking gadgets/cables that do not need class control messaging or descriptor choreography; driver methods are almost entirely inherited from usbnet.

Risks: support is highly configuration-dependent and the `#warning` indicates a build with no enabled hardware is meaningless; interoperability is explicitly incomplete for some chips/cables; comments note unplug/replug and Windows framing mismatches.

Study notes: this file is mostly policy and device coverage, not logic. Focus on which hardware paths are enabled and what minimal quirks each `driver_info` contributes.

## `sources/bpf-next/drivers/net/usb/ch9200.c`

Purpose: usbnet driver for QinHeng CH9200 USB Ethernet adapters using vendor control accesses to MAC/MII register space plus custom framing.

Important symbols/configuration: `control_read()`/`control_write()` implement vendor requests `REQUEST_READ`/`REQUEST_WRITE`; register offsets map MAC/MII state (`MAC_REG_*`); `ch9200_mdio_read`/`write` expose internal PHY register access; `ch9200_tx_fixup()` prepends a 64-byte hardware header duplicated at offsets 0 and 48; `ch9200_rx_fixup()` trims based on a trailer length field near the end of the URB; `ch9200_bind()` programs thresholds, FIFO depth, pause/flow control, an undocumented register `254`, MAC control, and fetches MAC address.

Dependencies: usbnet, MII helpers, vendor-specific register protocol.

Integration role: installs `status`, `link_reset`, and framing hooks on top of usbnet and binds only a single VID/PID.

Risks: `control_write()` always returns `0` on non-negative USB result, even if earlier `err` was normalized to `-EINVAL`, so short writes are effectively ignored; hardware init relies on magic constants and an undocumented register; RX framing trusts a trailer offset without much validation.

Study notes: the likely bug in `control_write()` is worth flagging first when auditing behavior. After that, inspect the 64-byte TX encapsulation and MAC-register programming sequence.

## `sources/bpf-next/drivers/net/usb/cx82310_eth.c`

Purpose: usbnet driver for the USB Ethernet mode of Conexant CX82310-based ADSL routers, with a private command channel and custom multi-packet RX framing.

Important symbols/configuration: `cx82310_cmd()` sends 64-byte command packets over bulk endpoint `0x01`, optionally waits for a validated reply, and copies payload bytes from offset 4; `CMD_ETHERNET_MODE` is required to enable Ethernet mode; `struct cx82310_priv` only holds delayed re-enable work; `dev->partial_data`, `partial_len`, and `partial_rem` support packet fragments spanning 4 KB URBs; `cx82310_rx_fixup()` handles length-prefixed packets, odd-byte padding, router reboot sentinel `0xffff`, and fragment reassembly.

Dependencies: usbnet, bulk-message command channel, workqueues for post-reboot re-enable, USB string descriptor filtering to reject ADSL modem mode.

Integration role: hooks custom bind/unbind plus RX/TX framing into usbnet; bind waits for firmware readiness using repeated link-status commands before enabling Ethernet and reading MAC.

Risks: command protocol is largely reverse-engineered and sparsely documented; reply polling retries empty bulk replies only a fixed number of times; RX fixup must preserve cross-URB fragments correctly and stores partial data in `dev->partial_data`; reboot detection via `0xffff` length is device-specific and could misfire on corruption.

Study notes: the comments in `cx82310_rx_fixup()` describe the on-wire framing better than any external abstraction. Follow bind sequence closely because initialization order appears essential.

## `sources/bpf-next/drivers/net/usb/dm9601.c`

Purpose: usbnet driver for Davicom DM96xx USB Fast Ethernet chips, covering register I/O, EEPROM/PHY shared access, multicast filtering, custom RX/TX framing, and link status handling.

Important symbols/configuration: `dm_read`/`dm_write` wrap vendor control transfers; `dm_read_shared_word()` / `dm_write_shared_word()` serialize EEPROM/PHY indirect access through `DM_SHARED_*` registers under `dev->phy_mutex`; `dm9601_bind()` resets hardware, reads MAC, handles DM9620 mode switching, powers PHY, sets multicast, and restarts autoneg; `dm9601_rx_fixup()` parses 3-byte RX status/length headers and strips 4-byte CRC; `dm9601_tx_fixup()` prepends a 2-byte length field and adds padding to avoid known dm962x TX FIFO errata.

Dependencies: usbnet, MII/ethtool MII helpers, EEPROM access via shared register window, multicast CRC hashing.

Integration role: classic usbnet mini-driver with custom `netdev_ops`/`ethtool_ops`, `status`, `link_reset`, and per-chip quirks behind one driver table spanning many rebadged devices.

Risks: shared-word polling loops are timeout-sensitive; invalid EEPROM MAC falls back to usbnet-generated address and writes it back; TX padding workaround is subtle and tied to retry behavior/maxpacket alignment; RX status bit handling drops frames on many error combinations.

Study notes: start with `dm9601_bind()` and `dm_read_shared_word()` to understand control-plane access, then the RX/TX fixups. The dm9620 compatibility mode switch is one of the few explicit chip-version branches.

## `sources/bpf-next/drivers/net/usb/gl620a.c`

Purpose: usbnet framing driver for GeneSys GL620USB-A host-to-host links, where one USB transfer can bundle multiple packets with a simple count/length header scheme.

Important symbols/configuration: `struct gl_header` and `struct gl_packet` define the on-wire bundle layout; `genelink_rx_fixup()` reads a 32-bit packet count, iteratively extracts length-prefixed packets into new skbs, and leaves the final packet in-place for usbnet; `genelink_tx_fixup()` prepends packet count and packet length for a single outgoing frame and forces a short packet when transfer size hits `maxpacket`; `genelink_bind()` raises `hard_mtu` to `GL_RCV_BUF_SIZE` and adds 4 bytes to `hard_header_len`.

Dependencies: usbnet, simple skb cloning/copying, device-specific framing only.

Integration role: very thin driver_info attached to one VID/PID, using usbnet transport with custom framing and fixed endpoint numbers (`.in = 1`, `.out = 2`).

Risks: RX parser trusts declared packet counts and lengths after only minimal bounds checks; half-duplex GL620USB is explicitly unsupported; hard-coded framing constants and 64-byte packet alignment assumptions may be brittle.

Study notes: the core logic is just the bundle format. Read the RX/TX fixups together; everything else is straightforward usbnet glue.
