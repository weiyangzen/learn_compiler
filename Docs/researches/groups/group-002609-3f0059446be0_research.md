## `sources/bpf-next/drivers/net/ethernet/nxp/lpc_eth.c`
- Purpose: platform Ethernet MAC driver for NXP LPC32xx-class hardware, exposing a `net_device`, MDIO bus, PHY attachment, NAPI RX/TX completion, suspend/resume, and basic ethtool hooks.
- Important symbols/configuration: large register/bitfield map for LPC ENET MAC; fixed ring sizing `ENET_RX_DESC=48`, `ENET_TX_DESC=16`, `ENET_MAXF_SIZE=1536`, `NAPI_WEIGHT=16`; `struct netdata_local` holds MMIO base, coherent/IRAM DMA arena, descriptor pointers, PHY/MII state, and link settings.
- Data path/integration: `lpc_eth_drv_probe()` maps MMIO, allocates coherent or IRAM-backed descriptor/buffer memory, reads or synthesizes MAC address, registers the netdev, then initializes the MDIO bus via `lpc_mii_init()`. `lpc_eth_open()` resets/init hardware and starts PHY+NAPI; TX copies skb payloads into preallocated DMA buffers in `lpc_eth_hard_start_xmit()`, RX copies from DMA buffers into fresh skbs in `__lpc_handle_recv()`.
- PHY/deps: relies on OF properties `phy-mode`, `phy-handle`, optional `use-iram`; uses phylib/mdiobus, `lpc32xx_set_phy_interface_mode()`, and optional IRAM helpers from `linux/soc/nxp/lpc32xx-misc.h`.
- Risks: no scatter-gather or zero-copy; TX/RX are memcpy-based. `__lpc_eth_init()` clears RX enable with `tmp &= ~LPC_COMMAND_RXENABLE | LPC_COMMAND_TXENABLE`, which depends on operator precedence and is easy to misread. RX allocates skbs per packet in poll path, so memory pressure directly drops frames. Interrupt handler disables all enabled IRQs and punts everything to NAPI, so stuck NAPI completion would stall traffic.
- Study notes: follow `__lpc_txrx_desc_setup()` for memory layout, `lpc_handle_link_change()` for how PHY updates MAC duplex/speed, and probe/remove suspend/resume for lifetime rules around clocks, DMA memory, and PHY state.

## `sources/bpf-next/drivers/net/ethernet/oa_tc6.c`
- Purpose: reusable OPEN Alliance TC6 MAC-PHY-over-SPI library implementing register access, MDIO emulation, data chunk framing/deframing, background SPI pumping, and a thin exported API for MAC-PHY based drivers.
- Important symbols/configuration: `struct oa_tc6` owns SPI buffers, internal PHY/mdiobus objects, one-slot TX staging (`ongoing_tx_skb`/`waiting_tx_skb`), RX reassembly skb, kthread, credits/chunk counters, and IRQ wakeup state. Constants encode TC6 control/data headers, chunk sizes (`64` byte payloads), max register burst (`128`), and max buffered TX chunks (`48`).
- Data/control flow: `oa_tc6_read/write_register[s]()` serialize control SPI transfers under `spi_ctrl_lock`; `oa_tc6_init()` resets the MAC-PHY, unmasks error interrupts, registers an MDIO bus, connects the internal PHY, enables config sync, seeds credits from `BUFFER_STATUS`, then starts a realtime SPI kthread plus IRQ. Runtime TX uses `oa_tc6_start_xmit()` to enqueue a single waiting skb; the SPI thread converts skb data into TC6 chunks and simultaneously drains RX chunks.
- PHY/deps: depends on SPI core, phylib, mdiobus, `FIELD_PREP/GET`, `readx_poll_timeout`, and the public ABI in `<linux/oa_tc6.h>`. It supports direct Clause 22 and selected Clause 45 MMD access via TC6 memory-map selectors.
- Risks: only one queued skb is supported; backpressure is implemented by stopping the netdev queue when `waiting_tx_skb` is occupied. RX reassembly assumes well-formed chunk ordering and treats several conditions (`HEADER_ERROR`, loss-of-frame, config unsync, bad RX header) as fatal/non-recoverable. `oa_tc6_mdiobus_read()` stores the result of `oa_tc6_read_register()` in a `bool ret`, which truncates negative error codes to `1`.
- Study notes: the key logic is in `oa_tc6_try_spi_transfer()`, `oa_tc6_process_spi_data_rx_buf()`, and `oa_tc6_prcs_rx_chunk_payload()`. This file is a framework, not a PCI/platform driver: integration happens through exported symbols like `oa_tc6_init()`, `oa_tc6_exit()`, `oa_tc6_start_xmit()`, and register helpers.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/Kconfig`
- Purpose: top-level Kconfig menu gate for OKI Semiconductor Ethernet drivers.
- Important symbols/configuration: defines `NET_VENDOR_OKI` as a vendor visibility switch, default `y`, gated by `PCI`.
- Integration role: conditionally includes `drivers/net/ethernet/oki-semi/pch_gbe/Kconfig`, so all actual driver options are nested beneath this vendor menu.
- Risks: none in code terms; the visible effect is purely configurational.
- Study notes: this is the entry point that makes the `pch_gbe` subtree reachable in kernel config UIs.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/Makefile`
- Purpose: build-system entry for OKI Ethernet drivers.
- Important symbols/configuration: `obj-$(CONFIG_PCH_GBE) += pch_gbe/`.
- Integration role: delegates compilation to the `pch_gbe` subdirectory only when `CONFIG_PCH_GBE` is enabled.
- Risks: none beyond standard Kbuild wiring.
- Study notes: confirms there is only one driver family in this vendor subtree in the provided subset.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/Kconfig`
- Purpose: Kconfig for the OKI/Intel EG20T-compatible PCI GbE driver.
- Important symbols/configuration: `CONFIG_PCH_GBE` is `tristate`; depends on `PCI`, `PTP_1588_CLOCK`, and architecture constraints `(MIPS_GENERIC || X86_32 || COMPILE_TEST)`; selects `MII`, `PTP_1588_CLOCK_PCH`, and `NET_PTP_CLASSIFY`.
- Integration role: ties the driver to PTP timestamp support and legacy MII helpers, indicating the implementation exposes both ordinary Ethernet and PTP hardware timestamp features.
- Risks: architecture dependency is narrow; enabling under unsupported runtime platforms would rely on `COMPILE_TEST` only.
- Study notes: the help text shows the driver is shared across Intel EG20T PCH and OKI/ROHM companion chips with compatible MAC blocks.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/Makefile`
- Purpose: object list for the `pch_gbe` driver.
- Important symbols/configuration: `pch_gbe.o` is built from `pch_gbe_phy.o`, `pch_gbe_ethtool.o`, `pch_gbe_param.o`, and `pch_gbe_main.o`.
- Integration role: shows file-level decomposition: PHY helpers, ethtool support, module parameter parsing, and core PCI/netdev logic.
- Risks: none; this is straight build composition.
- Study notes: there is no separate MAC file even though `pch_gbe.h` has “pch_gbe_mac.c” comments; MAC helpers are implemented inside `pch_gbe_main.c` in this subset.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe.h`
- Purpose: primary shared header for the PCH GbE driver, defining register layout, descriptor formats, ring/buffer state, statistics, private adapter state, feature constants, and cross-file prototypes.
- Important symbols/configuration: `struct pch_gbe_regs` mirrors MMIO register order; `struct pch_gbe_rx_desc`/`pch_gbe_tx_desc` define DMA descriptors; `struct pch_gbe_tx_ring`/`pch_gbe_rx_ring` and `struct pch_gbe_adapter` are the core runtime objects. Constants cover interrupt bits, flow control modes, WoL flags, RGMII/MII mode bits, and descriptor count ranges.
- Dependencies: pulls in PCI, netdevice, ethtool, MII, vmalloc, and TCP/IP headers; declares interfaces used by `main`, `phy`, `param`, and `ethtool` translation units.
- Integration role: this is the ABI between the driver’s C files; hardware access uses typed `__iomem` pointers into `struct pch_gbe_regs`.
- Risks: dense register/bit macro surface makes misuse easy. Several struct members imply tight lifetime constraints (`ptp_pdev`, ring pointers, DMA pools). Header comments mention `pch_gbe_mac.c` even though implementation is elsewhere, which can mislead code navigation.
- Study notes: start here to understand descriptor ownership, stats accounting fields, and which operations are cross-module versus local helpers.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_ethtool.c`
- Purpose: ethtool operations for the PCH GbE driver: link settings, register dump, WoL, ring sizing, pause config, and driver-specific statistics export.
- Important symbols/configuration: `pch_gbe_gstrings_stats[]` maps `struct pch_gbe_hw_stats` fields to ethtool strings; `pch_gbe_ethtool_ops` registers callbacks; `pch_driver_version` is `"1.01"`.
- Integration role: uses `adapter->mii` for link negotiation control, `pch_gbe_update_stats()` for stat snapshots, and resource management helpers from `pch_gbe_main.c` when ring sizes change.
- Risks: `pch_gbe_set_ringparam()` clamps `tx_pending` using `PCH_GBE_MIN_RXD` instead of `PCH_GBE_MIN_TXD`; currently those constants match, but the expression is semantically wrong. When the interface is running, it swaps out ring structs dynamically, so error handling must preserve old rings carefully.
- Study notes: good file for understanding operator-facing knobs. `get_regs()` dumps both MAC MMIO and all 32 PHY MII registers, which is useful for debugging hardware state.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_main.c`
- Purpose: core PCI/netdev implementation for the PCH/OKI Gigabit Ethernet device, including probe/remove, open/stop, DMA ring management, interrupt/NAPI handling, multicast programming, watchdog link maintenance, WoL, PCI error recovery, suspend/resume, and PTP timestamp hooks.
- Important symbols/configuration: `PCH_GBE_MAR_ENTRIES=16`, `DSC_INIT16=0xC000`, watchdog period `5*HZ`, BAR index `1`, RX buffer thresholds, feature flags, and several helper macros (`PCH_GBE_DESC_UNUSED`, descriptor accessors). `pch_gbe_netdev_ops` wires ndo callbacks; `pch_gbe_pcidev_id[]` includes MinnowBoard-specific platform data.
- Data path/integration: `pch_gbe_probe()` enables PCI, maps BAR, initializes adapter state, resets MAC, initializes PHY and options, then registers the netdev. `pch_gbe_open()` allocates descriptor rings and powers up PHY; `pch_gbe_up()` programs MAC/DMA, allocates RX pool and TX skbs, enables RX DMA/MAC, NAPI, IRQ, and queue. TX path copies skb data into preallocated per-descriptor skb buffers with 2-byte padding, then maps DMA and advances `TX_DSC_SW_P`. RX path in `pch_gbe_clean_rx()` unmaps RX buffers, copies from coherent pool into skb, timestamps if enabled, and feeds GRO.
- Dependencies: PCI core, NAPI, MII helpers, PTP classification and `ptp_pch` support, GPIO lookup/reset handling for MinnowBoard AR803X PHYs, plus helper modules declared in `pch_gbe.h`.
- Risks: heavy copy-based buffering on both TX and RX; no scatter-gather. Interrupt handler has nested `if` formatting around `PCH_GBE_INT_RX_FIFO_ERR` that is legal but easy to misread. Link maintenance uses legacy `mii_ethtool_gset`/`ethtool_cmd`. RX pool allocation reserves an extra 2 MB (`PCH_GBE_RESERVE_MEMORY`) regardless of count, which is notable memory overhead. PTP TX timestamping polls in a busy loop.
- Study notes: follow `pch_gbe_up()/down()` for lifecycle, `pch_gbe_clean_rx()/clean_tx()` for descriptor semantics, and the MinnowBoard `platform_init` path for board-specific PHY reset behavior.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_param.c`
- Purpose: module-parameter parsing and validation for descriptor counts, speed/duplex/autoneg advertisement, flow control, and checksum offload defaults.
- Important symbols/configuration: module params `TxDescriptors`, `RxDescriptors`, `Speed`, `Duplex`, `AutoNeg`, `FlowControl`, `XsumRX`, `XsumTX`; helper `struct pch_gbe_option` supports enable/range/list validation; default advertisement mask is `0x2f`.
- Integration role: `pch_gbe_check_options()` writes validated values into `adapter->tx_ring`, `adapter->rx_ring`, `hw->mac`, `hw->phy`, and `netdev->features` during probe.
- Risks: option handling is global module state, so all devices share the same parameter values. Validation logs through `netdev_dbg`, so invalid values may be silent on normal log levels.
- Study notes: `pch_gbe_check_copper_options()` encodes the driver’s policy for forced speed/duplex vs autonegotiation and is the place to inspect if advertised capabilities look surprising at runtime.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.c`
- Purpose: PHY-specific support layered over the driver’s MIIM access path: ID probing, register read/write wrappers, resets, power management, link-mode initialization, and AR803X-specific tuning.
- Important symbols/configuration: IEEE MII register constants, AR8031 debug register offsets, `PHY_AR803X_ID`, TX clock delay bit `PHY_AR8031_SERDES_TX_CLK_DLY`, and hibernation-disable bit `PHY_AR8031_PS_HIB_EN`.
- Integration role: `pch_gbe_reset()` calls `pch_gbe_phy_get_id()`, `pch_gbe_phy_init_setting()`, and `pch_gbe_phy_set_rgmii()`. Probe and suspend/resume paths call power and reset helpers. Platform data in `struct pch_gbe_privdata` controls whether TX delay and hibernation-disable steps run.
- Risks: unknown PHY IDs cause AR803X-specific tuning helpers to return `-EINVAL`; the driver logs but otherwise depends on platform compatibility. `pch_gbe_phy_sw_reset()` does not poll for reset completion, it only delays `1us`.
- Study notes: the file shows the driver is not phylib-native; it programs PHY state through legacy MII helpers and device-specific MIIM transactions.

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_phy.h`
- Purpose: public header for PHY helper routines and PHY register-space sizing constants.
- Important symbols/configuration: `PCH_GBE_PHY_REGS_LEN=32`, `PCH_GBE_PHY_RESET_DELAY_US=10`, plus prototypes for ID, MIIM access, reset/power, RGMII setup, init settings, and hibernation control.
- Integration role: consumed by `pch_gbe_main.c` and `pch_gbe_ethtool.c`; it is the narrow interface to PHY handling for the rest of the driver.
- Risks: minimal; only API surface.
- Study notes: useful map for identifying which PHY operations are centralized in `pch_gbe_phy.c`.

## `sources/bpf-next/drivers/net/ethernet/pasemi/Kconfig`
- Purpose: Kconfig menu for PA Semi Ethernet support.
- Important symbols/configuration: `NET_VENDOR_PASEMI` vendor gate and `PASEMI_MAC` tristate for the PA Semi 1/10G MAC, depending on `PPC_PASEMI && PCI` and selecting `PHYLIB`.
- Integration role: exposes the `pasemi_mac_driver` build target only on PA Semi PowerPC systems.
- Risks: none in implementation terms; purely configuration metadata.
- Study notes: the help text shows the target is an on-chip MAC, not a discrete board family.

## `sources/bpf-next/drivers/net/ethernet/pasemi/Makefile`
- Purpose: build file for the PA Semi Ethernet driver.
- Important symbols/configuration: builds `pasemi_mac_driver.o` from `pasemi_mac.o` and `pasemi_mac_ethtool.o` under `CONFIG_PASEMI_MAC`.
- Integration role: confirms the driver is split into core and ethtool support objects.
- Risks: none.
- Study notes: no source for these objects is included in the prompt, so this file only establishes compilation structure.
