## `sources/bpf-next/drivers/net/ethernet/adaptec/starfire.c`
- Purpose: legacy PCI Ethernet driver for the Adaptec 6915 Starfire MAC, implemented as a `pci_driver` with classic `net_device_ops`, NAPI receive polling, MII/ethtool support, optional VLAN acceleration, and firmware-backed checksum/frame-processor support.
- Important symbols/config: module params tune runtime behavior (`max_interrupt_work`, `mtu`, `debug`, `rx_copybreak`, `intr_latency`, `small_frames`, `enable_hw_cksum`). Compile-time feature switches shape behavior: `HAS_BROKEN_FIRMWARE` adds TX padding constraints, `ZEROCOPY` enables SG/checksum features, `VLAN_SUPPORT` follows `CONFIG_VLAN_8021Q`, and `ADDR_64BITS` selects 32/64-bit descriptor formats and register bits.
- Core data path: `netdev_private` owns DMA-coherent RX/TX rings and completion queues; `starfire_init_one()` probes PCI BAR0, reads EEPROM MAC, resets hardware, sets features, and scans PHYs through `mdio_read`/`mdio_write`. `netdev_open()` allocates queue memory, programs descriptor/completion registers, loads `adaptec/starfire_{rx,tx}.bin`, then enables RX/TX and optional GFP checksum engines. TX runs through `start_tx()`, completion cleanup happens in `intr_handler()`, and RX is split between `intr_handler()`, `netdev_poll()`, `__netdev_rx()`, and `refill_rx_ring()`.
- Dependencies/integration: tied to Linux PCI, DMA, MII, ethtool, NAPI, firmware loader, VLAN, and skbuff APIs; exported as a normal netdev via `register_netdev()`, with suspend/resume handled through `SIMPLE_DEV_PM_OPS`.
- Risks/study notes: the driver is heavily hardware-quirk-driven and uses old networking patterns (`struct net_device_stats`, direct `dev->stats` mutation, printk-heavy logging). Ring accounting is subtle because TX descriptors may wrap early and consume variable slots. RX alignment/copy behavior is architecture-sensitive. Firmware presence changes checksum/processor behavior materially, so study `HAS_BROKEN_FIRMWARE`, `RxComplType`, and descriptor format selection first when tracing bugs.

## `sources/bpf-next/drivers/net/ethernet/adi/Kconfig`
- Purpose: Kconfig entrypoint for Analog Devices Ethernet drivers.
- Important symbols/config: `NET_VENDOR_ADI` gates the submenu and defaults to `y` when `SPI` is enabled. `ADIN1110` is a `tristate` for the ADIN1110 MAC-PHY driver and depends on `SPI && NET_SWITCHDEV`.
- Dependencies/integration: selecting `ADIN1110` also selects `CRC8` and `PHYLIB`, matching the driver’s SPI CRC handling and internal PHY/MDIO integration.
- Risks/study notes: `NET_SWITCHDEV` is mandatory, so the driver is intentionally tied to bridge/switchdev support rather than being a plain SPI netdev. This file is the build-time contract for `adin1110.c`.

## `sources/bpf-next/drivers/net/ethernet/adi/Makefile`
- Purpose: build glue for the ADI Ethernet directory.
- Important symbols/config: `obj-$(CONFIG_ADIN1110) += adin1110.o` compiles the full driver into the kernel or as a module based on Kconfig.
- Dependencies/integration: directly maps `CONFIG_ADIN1110` from `Kconfig` to the implementation file.
- Risks/study notes: no composite objects or helper objects are split out, so all ADIN1110/ADIN2111 logic lives in a single translation unit.

## `sources/bpf-next/drivers/net/ethernet/adi/adin1110.c`
- Purpose: SPI network driver for the single-port ADIN1110 MAC-PHY and dual-port ADIN2111 switch/MAC-PHY, exposing one or two Linux netdevs while also registering an internal MDIO bus for embedded PHYs.
- Important symbols/config: register/bit definitions cover SPI control, MDIO proxying, TX/RX FIFOs, IRQ masks, MAC address filter slots, and forwarding flags. `adin1110_cfgs[]` differentiates ADIN1110 vs ADIN2111 by port count and expected PHY ID. `struct adin1110_priv` owns shared SPI state and `struct adin1110_port_priv` models each exposed netdev/port.
- Core data path: SPI register access is centralized in `adin1110_read_reg()`, `adin1110_write_reg()`, and `adin1110_set_bits()`, with optional CRC controlled by device property `adi,spi-crc`. RX IRQ handling (`adin1110_irq()`) reads status/TX space, drains per-port frames via `adin1110_read_frames()` and `adin1110_read_fifo()`, then clears interrupt sources. TX is queue-based: `adin1110_start_xmit()` checks cached FIFO space, enqueues the skb, and `adin1110_tx_work()` serializes actual SPI writes through `adin1110_write_fifo()`.
- Dependencies/integration: depends on SPI, PHYLIB, `mii_bus`, switchdev notifiers, bridge/STP state, workqueues, and threaded IRQs. `adin1110_register_mdiobus()` exposes the internal PHYs to PAL; `adin1110_probe_netdevs()` allocates per-port netdevs, connects PHYs, requests the shared IRQ, and registers the netdevs.
- Switching/forwarding role: the ADIN2111 path uses switchdev and bridge notifiers to mirror STP state and software FDB events into hardware MAC filter slots. `adin1110_hw_forwarding()` enables cut-through mode and repurposes slots `ADIN_MAC_FDB_ADDR_SLOT..15` for offloaded forwarding entries.
- Risks/study notes: most behavior is serialized on `priv->lock`, so latency and IRQ/workqueue interactions matter. TX space is maintained as a cached software counter updated in IRQ context, which is simple but worth checking when debugging stalls. Hardware forwarding is limited by 16 MAC slots total, with only slots 0-1 maskable. The driver assumes clause 22 MDIO only and uses `netif_rx()` rather than NAPI.

## `sources/bpf-next/drivers/net/ethernet/aeroflex/Kconfig`
- Purpose: Kconfig entry for the Aeroflex Gaisler GRETH Ethernet MAC driver.
- Important symbols/config: `GRETH` is a `tristate`, depends on `SPARC`, and selects `PHYLIB` plus `CRC32`.
- Dependencies/integration: the SPARC dependency matches the implementation’s use of Open Firmware/platform probing and SPARC-specific helpers.
- Risks/study notes: this is platform-restricted build plumbing; enabling it pulls in PHY support even for the non-gigabit path.

## `sources/bpf-next/drivers/net/ethernet/aeroflex/Makefile`
- Purpose: build glue for the Aeroflex directory.
- Important symbols/config: `obj-$(CONFIG_GRETH) += greth.o`.
- Dependencies/integration: single-object build; `greth.o` includes both driver logic and shared ABI definitions from `greth.h`.
- Risks/study notes: no separation between platform glue and core MAC logic, so symbol scope and conditional behavior are all in one object.

## `sources/bpf-next/drivers/net/ethernet/aeroflex/greth.c`
- Purpose: platform/Open Firmware Ethernet driver for Aeroflex Gaisler GRETH MACs, supporting both 10/100 and gigabit-capable variants with different DMA models.
- Important symbols/config: module params `greth_debug`, `macaddr[]`, and `greth_edcl` shape logging, MAC override, and EDCL link behavior. Register access is abstracted by `GRETH_REG*` macros. Runtime capability flags (`gbit_mac`, `multicast`, `edcl`, `mdio_int_en`) are derived from hardware control bits during probe.
- Core data path: `greth_init_rings()` allocates coherent descriptor rings and either fixed DMA buffers (10/100) or per-skb DMA mappings (gigabit). TX uses `greth_start_xmit()` for copy-based 10/100 and `greth_start_xmit_gbit()` for scatter/gather gigabit. RX similarly splits into `greth_rx()` and `greth_rx_gbit()`. Interrupts only disable IRQs and schedule NAPI; actual cleanup and receive work runs in `greth_poll()`.
- Dependencies/integration: integrates with platform/OF probing, PHYLIB (`mdiobus_*`, `phy_connect_direct()`), DMA mapping, NAPI, ethtool, and netdev APIs. `greth_of_probe()` resets hardware, discovers capabilities, initializes MDIO, allocates rings, sets MAC address from module param/OF/SPARC idprom, configures feature flags, and registers the netdev.
- Variant split: the non-gigabit path uses persistent RX/TX bounce buffers and memcpy-based transmit/receive handling; the gigabit path supports SG and checksum offload and rotates skb-backed DMA mappings through the rings.
- Risks/study notes: the driver mixes very old OF/platform patterns (`of_ioremap`, `platform_device` resources, global `macaddr[]` incrementing) with newer NAPI/PHYLIB conventions. Probe ordering is unusual because `register_netdev()` happens before `netif_napi_add()`. The two MAC modes differ enough that debugging requires identifying the `gbit_mac` branch first.

## `sources/bpf-next/drivers/net/ethernet/aeroflex/greth.h`
- Purpose: shared hardware ABI/header for `greth.c`.
- Important symbols/config: defines register bit masks for control/status/MDIO, TX/RX descriptor status bits, ring sizes (`GRETH_{TX,RX}BD_NUM` = 128), buffer sizing (`MAX_FRAME_SIZE` = 1520), and the on-device register layout `struct greth_regs`.
- Data structures: `struct greth_bd` is the DMA descriptor ABI (`stat`, `addr`), and `struct greth_private` stores per-device rings, buffer pointers, DMA addresses, PHY/link state, feature flags, and NAPI/locking objects.
- Dependencies/integration: depends on `linux/phy.h`; everything here is consumed directly by `greth.c`.
- Risks/study notes: this header is effectively the contract between software and the GRETH hardware. Descriptor bit meanings and fixed ring sizes are central to both RX/TX implementations, so this file is the best starting point when correlating driver logic to hardware behavior.

## `sources/bpf-next/drivers/net/ethernet/agere/Kconfig`
- Purpose: Kconfig entrypoint for Agere Ethernet drivers.
- Important symbols/config: `NET_VENDOR_AGERE` is a vendor submenu gate depending on `PCI`; `ET131X` is a `tristate` for Agere ET-1310 gigabit support.
- Dependencies/integration: selecting `ET131X` also selects `PHYLIB` and `CRC32`, indicating a PCI Ethernet driver with PHY management and CRC/hash needs.
- Risks/study notes: this file only exposes build-time availability; the actual implementation file is not part of the provided subset.

## `sources/bpf-next/drivers/net/ethernet/agere/Makefile`
- Purpose: build glue for the Agere directory.
- Important symbols/config: `obj-$(CONFIG_ET131X) += et131x.o`.
- Dependencies/integration: binds `CONFIG_ET131X` to the ET131x driver object.
- Risks/study notes: the subset contains only the build/config entry, so any ABI/runtime research for ET131x requires the missing `et131x.c` or related sources.
