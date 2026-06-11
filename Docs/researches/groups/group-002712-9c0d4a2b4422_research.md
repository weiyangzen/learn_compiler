## `sources/bpf-next/drivers/net/usb/rndis_host.c`
- Purpose: generic host-side RNDIS transport for `usbnet`-based USB NICs, including Microsoft ActiveSync-style quirks and a few vendor variants.
- Important symbols: `rndis_command()` is the core control-plane RPC loop; `rndis_query()` wraps OID queries; `generic_rndis_bind()` performs CDC bind, RNDIS init, medium checks, MAC discovery, and packet-filter enable; `rndis_rx_fixup()`/`rndis_tx_fixup()` translate between Ethernet frames and `rndis_data_hdr`; `rndis_status()` handles notification URBs; `rndis_info`/`rndis_poll_status_info`/`zte_rndis_info` select behavior bits.
- Dependencies: heavy use of `usbnet`, CDC control messaging (`USB_CDC_SEND_ENCAPSULATED_COMMAND` / `GET_ENCAPSULATED_RESPONSE`), `rndis_host.h` message layouts/OIDs, and `cdc_state` stored in `dev->data`.
- Integration role: exported helpers (`rndis_status`, `rndis_command`, `generic_rndis_bind`, `rndis_unbind`, `rndis_rx_fixup`, `rndis_tx_fixup`) let other USB network drivers reuse the RNDIS protocol implementation; the local `usb_driver` also binds directly to common RNDIS-class interfaces.
- Risks: request/response handling is explicitly not generalized for concurrent callers; control timeouts/retry counts are magic constants; keepalive handling is incomplete (`FIXME`); ActiveSync payload-size quirks are protocol folklore rather than spec-backed; malformed batched RX packets drop the whole skb; ZTE path may randomize locally-administered device MACs.
- Study notes: this file is mostly protocol glue over `usbnet`, not a full standalone NIC driver; the most valuable path to trace is `usbnet_probe()` -> `rndis_bind()` -> `generic_rndis_bind()` -> `rndis_command()`.

## `sources/bpf-next/drivers/net/usb/rtl8150.c`
- Purpose: standalone USB Ethernet driver for Realtek RTL8150-class 10/100 adapters, managing URBs, MII access, MAC programming, and simple suspend/resume without `usbnet`.
- Important symbols: `get_registers()`/`set_registers()` do vendor control I/O; `read_mii_word()`/`write_mii_word()` bit-bang PHY access through device registers; `rtl8150_open()`/`rtl8150_close()` start and stop RX, TX, and interrupt URBs; `read_bulk_callback()`/`write_bulk_callback()`/`intr_callback()` are the core data/control callbacks; `rtl8150_set_multicast()` programs receive mode asynchronously; `rtl8150_probe()` allocates the netdev and validates endpoints.
- Dependencies: raw USB control/bulk/int URBs, tasklets for RX recovery (`rx_fixup` tasklet), legacy MII register model, ethtool, and classic `net_device_ops`.
- Integration role: this driver does everything itself instead of reusing `usbnet`; it owns skb pooling, queue flow control, link indication, and device lifecycle.
- Risks: many register accesses ignore return values; RX recovery can reschedule the tasklet indefinitely under persistent failure; private `SIOCDEVPRIVATE` ioctls expose old-style PHY access; link and stats handling are callback-driven rather than NAPI-based; unplug/error handling relies on flag checks in many paths.
- Study notes: the core architecture is “three URBs plus skb pool plus tasklet.” Trace `rtl8150_probe()` -> `rtl8150_open()` -> callbacks for the main control flow.

## `sources/bpf-next/drivers/net/usb/sierra_net.c`
- Purpose: `usbnet`-based USB-to-WWAN driver for Sierra Wireless “Direct IP” modems, translating proprietary HIP-framed traffic and modem indications into Ethernet-like packets.
- Important symbols: `struct sierra_net_data` stores link state, HIP templates, work/timer state, and interface number; `parse_hip()`/`build_hip()` parse and emit the Sierra HIP header; `sierra_net_kevent()` consumes modem responses and LSI/restart/sync indications; `sierra_net_dosync()` drives modem sync/restart negotiation; `sierra_net_rx_fixup()`/`sierra_net_tx_fixup()` strip/add HIP framing; `sierra_net_bind()` validates firmware capability and configures the link.
- Dependencies: `usbnet`, USB CDC notifications and encapsulated responses, a private HIP message format, workqueues/timers, and MII-style ethtool helpers via `usbnet`.
- Integration role: plugs into `usbnet_probe()` through `sierra_net_info_direct_ip`; after bind, `sierra_net_probe()` explicitly starts status handling with `usbnet_status_start()` and kicks the sync sequence.
- Risks: protocol parsing is strict and drops packets on framing mismatch; control-response buffer is fixed at 1024 bytes; `link_up` gating in TX means traffic is dropped until modem signaling succeeds; sync handling depends on timer/work scheduling and repeated MSYNC sends; only documented/observed HIP message types are handled.
- Study notes: the driver’s “network” behavior is secondary to control-plane state management. The critical study path is response notification -> `sierra_net_kevent()` -> LSI parsing -> `usbnet_link_change()`.

## `sources/bpf-next/drivers/net/usb/smsc75xx.c`
- Purpose: `usbnet` driver for SMSC/Microchip LAN7500/LAN7505 USB 2.0 Gigabit Ethernet devices, covering register I/O, PHY management, checksum offload, multicast filtering, EEPROM, suspend/WoL, and reset/init sequencing.
- Important symbols: register helpers `smsc75xx_read_reg()`/`write_reg()` and `_nopm` variants; MDIO helpers `smsc75xx_mdio_read()`/`write()`; EEPROM helpers; dataport RAM access via `smsc75xx_dataport_write()`; `smsc75xx_reset()` is the main hardware init sequence; `smsc75xx_set_multicast()` plus `smsc75xx_deferred_multicast_write()` manage hash filtering; `smsc75xx_suspend()`/`resume()` implement multiple suspend modes and WoL programming; RX/TX data shaping lives in `smsc75xx_rx_fixup()`/`tx_fixup()`.
- Dependencies: `usbnet`, `smsc75xx.h` register map, MII helpers, ethtool EEPROM/WoL APIs, device-tree MAC lookup, workqueues, and non-PM USB command variants for suspend paths.
- Integration role: `smsc75xx_info` supplies `bind`, `reset`, `link_reset`, `status`, packet fixups, and `manage_power`, so `usbnet` handles the generic transport while this file owns chip-specific policy and register programming.
- Risks: initialization and suspend/resume are long ordered register sequences with many failure points; multicast/filter state uses deferred work and has an explicit race comment in `set_features`; private state is stored in `dev->data[0]`, not `driver_priv`; autosuspend/WoL mode selection is complex and easy to regress; RX batching/parser logic is alignment-sensitive.
- Study notes: the most important conceptual split is “generic USB transport in `usbnet`” versus “device register programming here.” Read `smsc75xx_bind()` and `smsc75xx_reset()` together.

## `sources/bpf-next/drivers/net/usb/smsc75xx.h`
- Purpose: register/bitfield map for the LAN75xx family, including USB vendor requests, MAC/RX/TX command formats, PHY registers, dataport RAM selectors, EEPROM control, interrupt status, and WoL/filter programming.
- Important symbols/configuration: `TX_CMD_A/B` and `RX_CMD_A/B` define on-wire framing metadata; `PMT_CTL`, `WUCSR`, `WUF_CFGX`, and `WUF_MASKX` drive suspend and wakeup; `RFE_CTL` controls receive filtering/checksum; `DP_SEL`/`DP_CMD`/`DP_DATA` define the dataport abstraction; `MII_ACCESS` and `MII_DATA` back MDIO operations.
- Dependencies: consumed directly by `smsc75xx.c`; relies on kernel integer types and `BIT()`.
- Integration role: this header is effectively the hardware ABI for the driver and centralizes all register offsets/masks needed for reset, data path, EEPROM, PHY, and power management.
- Risks: register programming correctness depends entirely on these masks; naming is dense and easy to misuse; several related bitfields use subtly different suffix conventions.
- Study notes: for code reading, group the macros by subsystem: framing (`TX_CMD_*`, `RX_CMD_*`), PM/WoL (`PMT_CTL`, `WUCSR`, `WUF_*`), filter path (`RFE_CTL`, `DP_SEL_VHF_*`), then PHY/MII.

## `sources/bpf-next/drivers/net/usb/smsc95xx.c`
- Purpose: `usbnet` driver for SMSC95xx/LAN95xx USB Ethernet chips, with deeper phylib integration than `smsc75xx`: MDIO bus creation, PHY IRQ domain wiring, pause-frame control, checksum offload, EEPROM, multicast, reset, and suspend/WoL.
- Important symbols: `smsc95xx_read_reg()`/`write_reg()` switch between normal and `_nopm` access based on `pm_task`; `smsc95xx_mdio_*` and `smsc95xx_mdiobus_*` expose an MDIO bus; `smsc95xx_reset()` performs chip init and transport tuning; `smsc95xx_set_multicast()` writes `HASHH/HASHL` and `MAC_CR` asynchronously; `smsc95xx_mac_update_fullduplex()` and `smsc95xx_phy_update_flowcontrol()` reconcile PHY state with MAC flow control; `smsc95xx_suspend()`/`resume()` implement feature-dependent WoL/autosuspend; RX/TX packet adaptation is in `smsc95xx_rx_fixup()`/`tx_fixup()`.
- Dependencies: `usbnet`, `smsc95xx.h`, phylib/MDIO, irqdomain/irqchip APIs, ethtool selftests, device-tree MAC lookup, and asynchronous USB control writes.
- Integration role: `bind()` creates the driver private state, IRQ domain, MDIO bus, and PHY attachment; afterwards `usbnet` provides the generic USB dataplane while this file coordinates MAC/PHY state and power management.
- Risks: PM correctness depends on `current == pdata->pm_task` to choose `_nopm` accessors; asynchronous multicast writes can reorder relative to state changes; PHY/IRQ domain setup is nontrivial and teardown-sensitive; WOL filter programming is feature/revision dependent; TX checksum offload contains a hardware workaround for short packets, so framing changes here are fragile.
- Study notes: compared with `smsc75xx`, this family is more phylib-centric. The key control chain is `bind()` -> `mdiobus_register()` -> `phy_connect_direct()` -> link-change callback.

## `sources/bpf-next/drivers/net/usb/smsc95xx.h`
- Purpose: register and bit definitions for the LAN95xx family, covering system control, MAC, RX/TX status words, MII access, checksum offload, WoL filter programming, and vendor PHY extensions.
- Important symbols/configuration: `TX_CMD_A_*`/`TX_CMD_B_*` and `RX_STS_*` define USB framing metadata; `HW_CFG`, `PM_CTRL`, `INT_EP_CTL`, `MAC_CR`, `AFC_CFG`, `WUFF`, and `WUCSR` are the main operational registers; feature-related constants such as `LAN9500_WUFF_NUM` vs `LAN9500A_WUFF_NUM` influence suspend logic.
- Dependencies: included by `smsc95xx.c`; designed around kernel bit ops and fixed-width integer types.
- Integration role: provides the full device-facing ABI used by reset, data path, MDIO/PHY, multicast hashing, pause control, and wakeup filter setup.
- Risks: mixed suffix conventions (`_` on many macros) make visual mistakes easy; wakeup filter programming requires interpreting several packed register formats correctly.
- Study notes: start with `MAC_CR`, `PM_CTRL`, `WUCSR`, `MII_ADDR`, and the RX/TX command/status words; most of the C file’s logic is just sequencing these fields safely.

## `sources/bpf-next/drivers/net/usb/sr9700.c`
- Purpose: lightweight `usbnet` driver for CoreChip SR9700 USB 1.1 Ethernet devices, with fixed 10 Mbps half-duplex assumptions, simple register I/O, EEPROM reads, and custom packet framing.
- Important symbols: `sr_read()`/`sr_write()` and single-register helpers perform vendor control transfers; `sr_read_eeprom_word()` backs ethtool EEPROM access; `sr9700_get_link()` reads `SR_NSR` and updates carrier; `sr9700_set_multicast()` programs a simple RX control byte with no real multicast hash; `sr9700_bind()` resets the chip/PHY and loads MAC; `sr9700_rx_fixup()`/`tx_fixup()` unpack and pack the device’s length-prefixed frame format; `sr9700_status()` reads status URBs.
- Dependencies: `usbnet`, `sr9700.h`, ethtool, device-side EEPROM/PHY reset registers, and async USB control writes for RX mode/MAC programming.
- Integration role: small `usbnet` subdriver that mostly customizes bind, link reporting, and packet fixups while delegating open/stop/xmit to `usbnet`.
- Risks: hardware capability is intentionally simplified to 10/Half only; there is no multicast filter beyond “all”; RX parsing trusts device-specific framing and drops on any mismatch; async control writes mean MAC/RX mode changes are fire-and-forget; EEPROM write support exists internally but is not exposed.
- Study notes: the distinctive part is the 3-byte RX/2-byte TX framing shim, not the control plane.

## `sources/bpf-next/drivers/net/usb/sr9700.h`
- Purpose: SR9700 register map, bit definitions, vendor request encodings, EEPROM timing constants, and packet framing sizes.
- Important symbols/configuration: `SR_NCR`, `SR_NSR`, `SR_RCR`, `SR_EPCR`, `SR_PAR`, `SR_PRR` are the major operational registers; `SR_RD_REGS`/`SR_WR_*` plus `SR_REQ_RD_REG`/`SR_REQ_WR_REG` define control transfer formats; `SR_TX_OVERHEAD` and `SR_RX_OVERHEAD` describe the framing used by fixup code.
- Dependencies: consumed by `sr9700.c`; relies on USB request-type macros from kernel headers.
- Integration role: acts as the hardware contract for simple MAC/PHY/eeprom access and receive/transmit framing.
- Risks: multicast and link capability limitations are visible at the register-definition level; several registers are effectively unused by the current driver.
- Study notes: for understanding the C file, the most important definitions are `SR_RCR` bits, `NSR_LINKST`, `EPCR_*`, and the packet-overhead constants.

## `sources/bpf-next/drivers/net/usb/sr9800.c`
- Purpose: `usbnet` driver for CoreChip SR9800 USB 2.0 Ethernet devices, derived in style from ASIX-class drivers and using custom vendor commands, MII access, EEPROM/WoL support, and multi-packet USB framing.
- Important symbols: `sr_read_cmd()`/`sr_write_cmd()` wrap vendor control transfers; `sr_rx_fixup()` and `sr_tx_fixup()` implement AX-style 32-bit length/complement framing and optional padding; `sr_mdio_read()`/`write()` gate software MII mode; `sr_get_phyid()` probes PHY identity; `sr9800_set_default_mode()` and `sr9800_reset()` program medium mode, RX control, IPG, and MAC restore; `sr9800_link_reset()` updates medium mode from negotiated MII state; `sr9800_bind()` configures LEDs, MAC, MII, PHY reset, and bulk-in size.
- Dependencies: `usbnet`, `sr9800.h`, MII/ethtool helpers, CRC32 for multicast hashing, VLAN header sizing, and `dev->data` overlay storage (`struct sr_data`).
- Integration role: uses `usbnet` for generic network-device behavior but owns chip reset, PHY access, framing, multicast, WOL, and medium-mode updates.
- Risks: a lot of behavior is driven by magic sleeps/reset sequences; private scratch/config data is packed into `dev->data` rather than a dedicated allocation; some helpers return register values even after logged read errors; multicast/WOL/eeprom state all share a compact improvised storage model.
- Study notes: the important design pattern is “vendor control path + MII mediation + ASIX-like bulk framing.” Trace `bind()` and `reset()` together to understand device bring-up.

## `sources/bpf-next/drivers/net/usb/sr9800.h`
- Purpose: command IDs, register bitfields, default mode constants, multicast filter sizing, WOL/monitor bits, bulk-in tuning table, and the compact `struct sr_data`/interrupt payload used by `sr9800.c`.
- Important symbols/configuration: `SR_CMD_*` values define the device command ABI; `SR_RX_CTL_*`, `SR_MEDIUM_*`, and `SR_SWRESET_*` are central to reset and link-mode programming; `SR9800_BULKIN_SIZE[]` maps USB-speed-dependent RX tuning; `DRIVER_FLAG` advertises `FLAG_FRAMING_AX`, `FLAG_LINK_INTR`, and `FLAG_MULTI_PACKET`.
- Dependencies: consumed directly by `sr9800.c`; uses kernel USB request flag macros and fixed-width types.
- Integration role: this header defines both the control protocol and the tiny private-data layout stored in `usbnet::data`.
- Risks: `struct sr_data` is explicitly size-constrained to the 20-byte `dev->data` storage, so adding fields is dangerous; the static bulk-in table in a header assumes a single translation unit use pattern.
- Study notes: for code comprehension, focus first on `SR_CMD_WRITE_RX_CTL`, `SR_CMD_WRITE_MEDIUM_MODE`, `SR_CMD_SW_RESET`, `SR_CMD_BULKIN_SIZE`, and `struct sr_data`.
