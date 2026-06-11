## `sources/bpf-next/drivers/net/ethernet/arc/emac_mdio.c`
- Purpose: ARC EMAC MDIO bus implementation for PHY register access and bus registration.
- Important symbols: `arc_mdio_complete_wait()` polls `R_STATUS & MDIO_MASK`; `arc_mdio_read()`/`arc_mdio_write()` program `R_MDIO`; `arc_mdio_reset()` toggles optional `phy-reset` GPIO; `arc_mdio_probe()`/`arc_mdio_remove()` own `mii_bus` lifetime.
- Dependencies: generic MDIO/of-MDIO APIs, GPIO descriptor API, and ARC register helpers/constants from `emac.h`.
- Integration role: generic EMAC core calls this to expose PHY management, optionally using a DT `mdio` child node or the MAC node itself for backward compatibility.
- Risks/study notes: timeout is effectively about 1 second (`40 * 25ms`); `phy-reset-duration` values over 1000 are forced to `1`, which looks like a likely clamp bug if the intent was “max 1s”; `bus->id` is set from the human-readable bus name, so uniqueness expectations are worth verifying.

## `sources/bpf-next/drivers/net/ethernet/arc/emac_rockchip.c`
- Purpose: Rockchip-specific glue layer around the generic ARC EMAC driver.
- Important symbols: `struct emac_rockchip_soc_data` carries GRF offsets and clock quirks; `emac_rockchip_set_mac_speed()` rewrites GRF speed bits; DT match table selects RK3036/RK3066/RK3188 settings.
- Dependencies: syscon/regmap for GRF access, common clock framework, optional PHY regulator, DT `phy-mode`, and generic `arc_emac_probe()`/`arc_emac_remove()`.
- Integration role: allocates the netdev/private wrapper, validates RMII-only operation, enables clocks/regulator, programs GRF mode/speed, then hands control to the shared ARC EMAC core.
- Risks/study notes: initial setup hardcodes RMII + 100M before PHY negotiation; only 10/100 are supported in the Rockchip speed callback; unwind paths are nontrivial because `refclk`, optional `macclk`, and optional regulator all have separate teardown requirements.

## `sources/bpf-next/drivers/net/ethernet/asix/Kconfig`
- Purpose: Kconfig surface for non-USB ASIX Ethernet drivers in this subtree.
- Important symbols: `NET_VENDOR_ASIX`, `SPI_AX88796C`, and `SPI_AX88796C_COMPRESSION`.
- Dependencies: `SPI_AX88796C` depends on `SPI` and `GPIOLIB`, and selects `PHYLIB`.
- Integration role: controls whether the AX88796C SPI driver is built, and whether SPI transfer compression is enabled by default at probe time.
- Risks/study notes: compression is described as runtime-tunable, so this config is only the default policy, not a hard capability gate.

## `sources/bpf-next/drivers/net/ethernet/asix/Makefile`
- Purpose: build rules for the ASIX driver subset shown here.
- Important symbols: `obj-$(CONFIG_SPI_AX88796C) += ax88796c.o` and `ax88796c-y := ax88796c_main.o ax88796c_ioctl.o ax88796c_spi.o`.
- Integration role: links the core netdev logic, ethtool/ioctl layer, and SPI transport helpers into one module/object.
- Study notes: the split is architectural, with `main` owning lifecycle/data path, `ioctl` owning ethtool/MDIO surface, and `spi` owning wire transport.

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_ioctl.c`
- Purpose: ethtool, private-flag, register-dump, ioctl, and MDIO access layer for AX88796C.
- Important symbols: `ax88796c_ethtool_ops`, private flag `"SPICompression"`, `ax88796c_mdio_read()`/`ax88796c_mdio_write()`, and pause-parameter setters/getters.
- Dependencies: PHY core helpers, `read_poll_timeout()`, SPI register access macros from `ax88796c_main.h`/`ax88796c_spi.h`, and `ax88796c_no_regs_mask` from `ax88796c_main.c`.
- Integration role: bridges netdev ethtool/ioctl calls into PHY state and chip register operations, under `spi_lock` where direct chip access is needed.
- Risks/study notes: register dump blindly iterates PHY registers and does not special-case read failures; private flag changes are rejected while the interface is up, which is important because compression affects the SPI framing contract.

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_ioctl.h`
- Purpose: shared declarations for AX88796C ethtool/ioctl/MDIO entry points.
- Important symbols: `ax88796c_ethtool_ops`, MDIO read/write prototypes, and `ax88796c_ioctl()`.
- Dependencies: ethtool/netdevice APIs plus `ax88796c_main.h`.
- Integration role: lets `main.c` hook the ethtool and ioctl surfaces while keeping the implementation split out.
- Study notes: power-management helper prototypes are declared here, but their implementations are not visible in the provided subset, so their behavior cannot be inferred from this prompt alone.

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_main.c`
- Purpose: main AX88796C SPI Ethernet driver: probe/remove, open/close, TX/RX, interrupt handling, PHY link tracking, and deferred work.
- Important symbols: module defaults `comp`, `msg_enable`, `no_regs_list`; worker/event bits `EVENT_INTR`, `EVENT_TX`, `EVENT_SET_MULTI`; `ax88796c_probe()`, `ax88796c_open()`, `ax88796c_work()`, `ax88796c_start_xmit()`, `ax88796c_receive()`, `ax88796c_handle_link_change()`.
- Dependencies: SPI transport helpers, register/descriptor ABI from `ax88796c_main.h`, generic PHY/MDIO/netdev APIs, device-tree MAC address helpers, and workqueue/per-CPU stats infrastructure.
- Integration role: builds the `net_device`, registers an internal MDIO bus, connects to the PHY, serializes chip access with `spi_lock`, prepends/removes AX88796C-specific TX/RX framing, and uses a workqueue to process IRQ/TX/multicast events outside hard IRQ context.
- Risks: `ax88796c_set_mac()` sets `MACCR_SPEED_100` in the full-duplex branch instead of `MACCR_DUPLEX_FULL`, which looks like a real programming bug; `ax88796c_set_features()` calls `ax88796c_set_csums()` without taking `spi_lock` even though `ax88796c_set_csums()` asserts that the lock is held; `IMR_DEFAULT` only enables `TXERR`, but the worker/ISR logic handles RX/link/TX-page events too, so interrupt-mask intent should be verified.
- Study notes: probe ignores the return values of `ax88796c_hard_reset()` and `ax88796c_reload_eeprom()`; TX framing uses chip-specific SOP/SEG/EOP headers and optional compressed SPI command width; multicast filtering is hash-based and programmed into `P3_MFAR*`.

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_main.h`
- Purpose: central AX88796C driver ABI header with state structs, register map, descriptor formats, and control bits.
- Important symbols: `struct ax88796c_device`, `struct ax88796c_pcpu_stats`, event/flow-control/private-flag bits, `struct tx_pkt_info`, `struct rx_header`, and the full page/register constant set.
- Dependencies: generic netdevice/MII headers and the SPI transport header.
- Integration role: shared contract between `main.c`, `ioctl.c`, and `spi.c`; this file defines the device-visible layout and most of the internal state model.
- Risks/study notes: `IMR_DEFAULT` is defined as `IMR_TXERR` only; TX/RX header bitfields are the hardware wire format, so any mismatch here would corrupt on-the-wire SPI frames; the header makes clear that compression support is modeled as a private flag (`AX_CAP_COMP`).

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_spi.c`
- Purpose: low-level SPI transport helpers for AX88796C register, status, RX queue, TX queue, and wakeup commands.
- Important symbols: `ax88796c_rx_cmd_buf`, `ax88796c_tx_cmd_buf`, `axspi_read_rxq()`, `axspi_write_txq()`, `axspi_read_reg()`, `axspi_write_reg()`, `axspi_read_status()`, `axspi_wakeup()`.
- Dependencies: Linux SPI core and `struct axspi_data` from `ax88796c_spi.h`.
- Integration role: backs the inline `AX_READ`/`AX_WRITE` macros used throughout the driver and encapsulates the compressed-vs-uncompressed SPI framing differences.
- Risks/study notes: `axspi_read_rxq()` appends transfers onto `ax_spi->rx_msg`, but no reinitialization is visible inside this function; correctness depends on caller-side message lifecycle being exactly right; register-read failure returns `0xFFFF`, so upper layers must treat that as transport failure, not valid data.

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_spi.h`
- Purpose: AX88796C SPI protocol definitions and transport abstraction.
- Important symbols: opcode constants such as `AX_SPICMD_READ_RXQ` and `AX_SPICMD_WRITE_REG`, `struct axspi_data`, `struct spi_status`, and inline wrappers `AX_READ`, `AX_WRITE`, `AX_READ_STATUS`, `AX_WAKEUP`.
- Dependencies: generic SPI and type headers.
- Integration role: hides raw SPI command construction from the higher driver layers and standardizes register/status access.
- Risks/study notes: `comp` changes command length and dummy-cycle behavior, so transport and higher-level framing must stay consistent; fixed 6-byte command/rx buffers mean protocol extensions would need header changes.

## `sources/bpf-next/drivers/net/ethernet/atheros/Kconfig`
- Purpose: Kconfig menu for Atheros/Attansic/Qualcomm Atheros Ethernet drivers in this tree slice.
- Important symbols: `NET_VENDOR_ATHEROS`, `AG71XX`, `ATL1/ATL2/ATL1E/ATL1C`, and `ALX`.
- Dependencies: vendor menu depends on `PCI || ATH79 || COMPILE_TEST`; individual drivers select `PHYLINK`, `MII`, `MDIO`, or `CRC32` as needed.
- Integration role: gates which subdrivers are built and encodes basic feature dependencies.
- Study notes: `AG71XX` implies `NET_SELFTESTS`, which matches the visible ethtool self-test hooks in `ag71xx.c`.

## `sources/bpf-next/drivers/net/ethernet/atheros/Makefile`
- Purpose: build dispatch for Atheros Ethernet drivers.
- Important symbols: object/subdirectory mappings for `ag71xx`, `atlx/`, `atl1e/`, `atl1c/`, and `alx/`.
- Integration role: ties the Kconfig options to either a single object (`ag71xx.o`) or family subdirectories.
- Study notes: `ATL1` and `ATL2` both reuse the `atlx/` directory, while `ALX` is separated as a modern standalone driver.

## `sources/bpf-next/drivers/net/ethernet/atheros/ag71xx.c`
- Purpose: full platform MAC driver for Atheros AR71xx/AR9xxx-family SoCs, including MAC/DMA rings, MDIO, phylink, ethtool stats, and NAPI.
- Important symbols: `struct ag71xx`, `struct ag71xx_ring`, `struct ag71xx_dcfg`, SoC match/config tables, phylink callbacks (`ag71xx_mac_config/link_up/link_down`), MDIO helpers, ring alloc/free/refill helpers, `ag71xx_poll()`, `ag71xx_interrupt()`, `ag71xx_probe()`.
- Dependencies: platform/of/of_mdio/of_net, clk/reset APIs, phylink, DMA/coherent allocation, NAPI, and net selftests.
- Integration role: probe maps the MAC MMIO block, infers `mac_idx` from known base addresses, creates/registers an MDIO bus from the DT `mdio` child, builds a phylink instance with SoC-specific supported interfaces, allocates TX/RX rings, and runs the data path via MMIO DMA descriptors plus NAPI.
- Risks: `ag71xx_change_mtu()` only updates `ndev->mtu` and `MAC_MFL`; it does not update `rx_buf_size` or rebuild RX rings, so increasing MTU while running looks unsafe; `ag71xx_mdio_probe()` uses a function-local `static struct mii_bus *mii_bus`, which is unnecessary shared state across probes; MDIO read code waits for not-busy but does not inspect `MII_IND_INVALID`, so bus/PHY absence may not be distinguished cleanly.
- Study notes: AR7100 uses descriptor splitting (`AG71XX_TX_RING_SPLIT`) to avoid DMA/TX issues; `tx_hang_workaround` and `restart_work` are explicit recovery paths for some SoCs; ethtool stat strings are backed directly by MAC counter registers listed in `ag71xx_statistics`.

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/Makefile`
- Purpose: build rules for the PCIe ALX driver.
- Important symbols: `obj-$(CONFIG_ALX) += alx.o` and `alx-objs := main.o ethtool.o hw.o`.
- Integration role: separates the driver into PCI/netdev core, ethtool surface, and hardware helper code.
- Study notes: `reg.h` is an implicit shared dependency for the visible ALX sources.

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/alx.h`
- Purpose: ALX driver-private type definitions shared across the submodule.
- Important symbols: `struct alx_buffer`, `struct alx_rx_queue`, `struct alx_tx_queue`, `struct alx_napi`, `struct alx_priv`, and quirk flag `ALX_DEV_QUIRK_MSI_INTX_DISABLE_BUG`.
- Dependencies: generic DMA/netdevice/spinlock headers and the hardware ABI in `hw.h`.
- Integration role: main.c uses these structures to model queue state, coherent descriptor memory, interrupt topology, locking, and deferred work.
- Risks/study notes: the topology supports up to 8 NAPI contexts, but the visible main path only allocates one RX queue and multiple TX queues; locking is intentionally split across `irq_lock`, `stats_lock`, and `mtx`.

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/ethtool.c`
- Purpose: ethtool implementation for ALX link settings, pause configuration, stats, and message level.
- Important symbols: `alx_gstrings_stats`, `ALX_NUM_STATS`, `alx_get/set_link_ksettings()`, `alx_get/set_pauseparam()`, `alx_get_ethtool_stats()`, and `alx_ethtool_ops`.
- Dependencies: `hw.h` for advertising/flow-control helpers and hardware stats, plus standard ethtool conversion helpers.
- Integration role: translates between user-facing ethtool APIs and the driver’s `hw->adv_cfg`, `hw->flowctrl`, and `struct alx_hw_stats`.
- Risks/study notes: stats string order must stay exactly aligned with `struct alx_hw_stats`; pause changes can trigger PHY renegotiation or MAC-only updates depending on current advertisement state, so `hw->adv_cfg` consistency matters.

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/hw.c`
- Purpose: low-level ALX hardware programming layer: MDIO/PHY access, MAC/PHY/PCIe reset, ASPM tuning, link setup, and stats accumulation.
- Important symbols: `alx_wait_mdio_idle()`, PHY read/write helpers, `alx_reset_mac()`, `alx_reset_phy()`, `alx_reset_pcie()`, `alx_setup_speed_duplex()`, `alx_post_phy_link()`, `alx_configure_basic()`, `alx_update_hw_stats()`.
- Dependencies: MMIO and register constants from `hw.h`/`reg.h`, MII/MDIO helpers, PCI config APIs, and delay primitives.
- Integration role: main.c calls into this file for bring-up, resets, runtime link changes, ASPM programming, MDIO ioctl backing, and counter collection.
- Risks: `ethadv_to_hw_cfg()` maps `ADVERTISED_1000baseT_Full` to `ALX_DRV_PHY_100 | ALX_DRV_PHY_DUPLEX`, which looks suspicious and should be checked against the ALX driver-register encoding; reset and PHY-tuning behavior varies heavily by silicon revision and board quirk (`lnk_patch`), so bug reports are likely hardware-specific; stats registers appear clear-on-read, so callers must preserve locking discipline.
- Study notes: the file contains both Clause 22 and emulated Clause 45 access paths; PHY state is mirrored into driver registers (`ALX_DRV`) to detect whether firmware/driver configuration is still valid.

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/hw.h`
- Purpose: shared ALX hardware ABI header covering descriptor layouts, register-facing bitfields, device state, stats schema, and MMIO accessors.
- Important symbols: descriptor structs `alx_txd`, `alx_rfd`, `alx_rrd`; `struct alx_hw_stats`; `struct alx_hw`; ISR groups such as `ALX_ISR_MISC/FATAL/ALERT`; helper macros `ALX_GET_FIELD` and `ALX_SET_FIELD`.
- Dependencies: PCI, MDIO, VLAN, and `reg.h`.
- Integration role: main.c, ethtool.c, and hw.c all depend on this as the canonical descriptor and state contract.
- Risks/study notes: the large descriptor comments are part of the offload ABI and explain how TSO/checksum descriptors must be populated; stats layout must remain synchronized with `alx_gstrings_stats` in `ethtool.c`; `hw->mdio` embeds the generic MII ioctl surface used by `main.c`.

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/main.c`
- Purpose: PCIe ALX netdev core handling probe/remove, IRQ model selection, ring/NAPI lifecycle, TX/RX data path, MDIO ioctl plumbing, PM, and PCI error recovery.
- Important symbols: `alx_probe()`, `__alx_open()`, `__alx_stop()`, `alx_activate()`, `alx_reinit()`, `alx_poll()`, IRQ handlers for legacy/MSI/MSI-X, `alx_start_xmit()`, `alx_check_link()`, `alx_pci_tbl`, and PM/error-handler callbacks.
- Dependencies: PCI/MSI/MSI-X, DMA coherent allocation, NAPI, generic MDIO (`mdio_if_info`), and the hardware helper layer in `hw.c`.
- Integration role: chooses interrupt mode, allocates a single coherent descriptor block constrained to one 4G physical range, wires multiple TX queues plus one RX queue into NAPI contexts, exposes PHY access through `mdio_if_info`, and delegates chip programming and resets to `hw.c`.
- Risks: RX processing assumes each packet consumes exactly one RFD (`RRD_NOR == 1`), and schedules a full reset otherwise; fallback from MSI-X to MSI/INTx rewrites queue/NAPI/ring resources, so IRQ bugs need end-to-end tracing through the fallback path; resume resets the PHY before checking `netif_running`, which is only safe because the device remains fully owned and mapped.
- Study notes: TX offload path uses an extra first descriptor for IPv6 TSOv2; `alx_fix_features()` disables TSO/TSO6 above `ALX_MAX_TSO_PKT_SIZE`; link handling re-enables PHY interrupts in software after clearing PHY internal status, rather than leaving them continuously armed.
