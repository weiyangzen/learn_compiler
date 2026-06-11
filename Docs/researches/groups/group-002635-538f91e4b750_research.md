## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_main.c`
Purpose: primary Samsung SXGBE netdev driver implementing probe/open/close, PHY attach, DMA ring lifecycle, NAPI RX/TX, interrupt handlers, feature toggles, stats, multicast filtering, and platform-driver entrypoints.

- Important symbols/config: module params `debug` and `eee_timer`; fixed ring defaults `DMA_TX_SIZE=512`, `DMA_RX_SIZE=1024`, `JUMBO_LEN=9000`, `TX_TIMEO=5000`; `sxgbe_netdev_ops`; hardware callback tables under `priv->hw->{mac,desc,dma,mtl}`; EEE flow via `sxgbe_eee_init()/sxgbe_disable_eee_mode()`.
- Dependencies: Linux netdev/PHY/MDIO/NAPI/DMA APIs, platform clock API, and local abstractions from `sxgbe_common.h`, `sxgbe_desc.h`, `sxgbe_dma.h`, `sxgbe_mtl.h`, `sxgbe_reg.h`.
- Integration role: central orchestrator for the SXGBE stack. It consumes register definitions and operation tables, allocates queue objects, configures DMA/MTL/MAC state, registers MDIO/netdev, and binds platform IRQs and PHY state into a working NIC.
- Visible risks: `sxgbe_open()` ignores `init_dma_desc_rings()` return value; RX-ring teardown never frees/unmaps preposted RX buffers before `free_rx_ring()`, so close/error paths appear to leak RX DMA mappings/SKBs; TX head DMA mappings are written into descriptors but not stored in `tx_skbuff_dma[]`, so cleanup misses unmaps for linear/TSO head data; `devm_request_irq()` is used in `ndo_open` without matching release in `ndo_stop`, which is atypical for reopenable netdevs; `sxgbe_poll_controller()` passes `dev` to `sxgbe_rx_interrupt()` even though that ISR expects an `sxgbe_rx_queue *`.
- More study notes: the driver supports multi-queue TX/RX, adaptive MTL threshold bumping from DMA interrupt status, MAC-side EEE/LPI bookkeeping, and hardware MMC counter reads. Also watch the error unwinds in `init_dma_desc_rings()` and `sxgbe_platform_probe()` interactions; the resource ownership model is uneven between devm-, kmalloc-, and dma_alloc-backed allocations.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mdio.c`
Purpose: Clause 22/Clause 45 MDIO bus implementation for SXGBE, including low-level register sequencing, busy-wait polling, and mii_bus registration.

- Important symbols/config: `SXGBE_SMA_{WRITE,PREAD,READ}_CMD`, `SXGBE_MII_BUSY`, `sxgbe_mdio_access_c22()`, `sxgbe_mdio_access_c45()`, and public `sxgbe_mdio_register()/sxgbe_mdio_unregister()`.
- Dependencies: `struct sxgbe_priv_data` for `ioaddr`, `clk_csr`, and `hw->mii` register offsets; Linux PHY/MDIO core (`mii_bus`, `mdiobus_register`, `mdiobus_get_phy`); register constants from `sxgbe_reg.h`.
- Integration role: provides the PHY-management backend used by `sxgbe_main.c` during probe and PHY attach. It bridges generic kernel PHY operations to SXGBE SMA register accesses.
- Visible risks: `sxgbe_mdio_register()` assumes `priv->plat->mdio_bus_data` is non-NULL; it computes an IRQ list but never assigns it to `mdio_bus->irq`, so PHY IRQ wiring looks incomplete; Clause 22 access hard-rejects PHY addresses `>= 4`, reflecting hardware limits that callers must know.
- Study notes: Clause 22 writes a bitmask into `SXGBE_MDIO_CLAUSE22_PORT_REG`, while Clause 45 uses `devad` in the address register. Busy-wait timeout is long (`3 * HZ`) and central to all transactions.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.c`
Purpose: implements the SXGBE MTL operation table: queue enable/disable, FIFO sizing, queue-to-DMA mapping, ETS/RAA mode selection, flow-control thresholds, and TX/RX threshold/store-and-forward programming.

- Important symbols/config: `sxgbe_mtl_init()`, `sxgbe_mtl_set_{tx,rx}fifosize()`, `sxgbe_set_{tx,rx}_mtl_mode()`, and exported `sxgbe_get_mtl_ops()`.
- Dependencies: MMIO accessors, MTL register/bit macros from `sxgbe_mtl.h` and `sxgbe_reg.h`.
- Integration role: this is the concrete backend behind `priv->hw->mtl`, invoked from `sxgbe_main.c` during open, threshold adjustment, and queue shutdown.
- Visible risks: most setters OR in mode/FIFO bits without clearing prior field contents first, so repeated reprogramming can accumulate stale TTC/RTC/FIFO encodings; this matters because `sxgbe_main.c` dynamically bumps thresholds from interrupt context.
- Study notes: RX dynamic DMA mapping is hardcoded by blasting `RX_QUEUE_DYNAMIC` into three map registers, and store-and-forward is represented differently for TX (`SXGBE_MTL_SFMODE`) and RX (`SXGBE_RX_MTL_SFMODE`).

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.h`
Purpose: MTL-facing constants and the `struct sxgbe_mtl_ops` interface contract used by the rest of the SXGBE driver.

- Important symbols/config: ETS/RAA masks, FIFO divisors, RX flow-control threshold enums, TX/RX threshold enums (`ttc_control`, `rtc_control`), and function-pointer table `struct sxgbe_mtl_ops`.
- Dependencies: generic bit macros like `BIT()`, plus consumers in `sxgbe_mtl.c` and `sxgbe_main.c`.
- Integration role: defines the hardware-programming ABI between common driver code and the MTL backend.
- Visible risks: several macros serve as raw masks or pre-shifted values without type/context protection, so callers must clear fields correctly before ORing; the interface exposes enable helpers but not full symmetric disable/reset coverage for every feature.
- Study notes: FIFO sizes are encoded in 256-byte units, and the flow-control threshold enum values are already hardware field encodings, not sizes in bytes.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_platform.c`
Purpose: platform-driver glue for SXGBE: DT parsing, resource mapping, IRQ discovery, MAC-address retrieval, PM hooks, and platform-driver registration.

- Important symbols/config: `sxgbe_probe_config_dt()`, `sxgbe_platform_probe()`, `sxgbe_platform_remove()`, `sxgbe_dt_ids`, and `sxgbe_register_platform()/sxgbe_unregister_platform()`.
- Dependencies: OF helpers (`of_get_phy_mode`, `of_alias_get_id`, `irq_of_parse_and_map`, `of_get_ethdev_address`), platform APIs, and core driver entrypoints `sxgbe_drv_probe()` / `sxgbe_drv_remove()`.
- Integration role: owns board-specific setup and hands a populated `sxgbe_plat_data` plus MMIO base to the core driver. It also populates per-queue IRQ numbers used later by `sxgbe_open()`.
- Visible risks: `sxgbe_platform_probe()` initializes `ndev` from `platform_get_drvdata()` before drvdata is set, then calls `sxgbe_drv_remove(ndev)` on failure, which looks wrong and can dereference NULL/stale state; successful remove path does not visibly dispose the IRQ mappings returned by `irq_of_parse_and_map()`.
- Study notes: DT parsing here is minimal: it only fills interface mode, bus id, and DMA burst parameters. PHY address, IRQ policy, and many optional platform knobs are expected to arrive via broader platform data structures.

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_reg.h`
Purpose: consolidated SXGBE register map and hardware bitfield macros for MAC, MDIO, MMC, MTL, DMA, VLAN, RSS, IEEE1588, and capability decoding.

- Important symbols/config: register bases `SXGBE_{CORE,MTL,DMA}_*`, queue/channel address macros, speed encodings `SXGBE_SPEED_{10G,2_5G,1G}`, capability extractors `SXGBE_HW_FEAT_*`, and DMA interrupt masks/status bits.
- Dependencies: consumed broadly by SXGBE MAC/DMA/MTL/MDIO code.
- Integration role: this header is the binary-interface layer between driver code and the controller MMIO layout.
- Visible risks: callers must handle field clearing and shifting correctly because most definitions are raw masks/encodings; naming has a few obvious typos (`TEMOTE_WOP`, `TSTMAP`) that can slow review and cross-checking against documentation.
- Study notes: capability registers are split across three `SXGBE_CORE_HW_FEA_REG(index)` locations, while TX/RX queue and DMA channel registers are generated by macros with fixed `0x80` spacing.

## `sources/bpf-next/drivers/net/ethernet/seeq/Kconfig`
Purpose: Kconfig menu for SEEQ-family Ethernet drivers.

- Important symbols/config: `NET_VENDOR_SEEQ`, `ARM_ETHER3`, and `SGISEEQ`.
- Dependencies: `ARM_ETHER3` depends on `ARM && ARCH_ACORN`; `SGISEEQ` depends on `SGI_HAS_SEEQ`; vendor menu depends on `HAS_IOMEM`.
- Integration role: controls whether the Seeq drivers under this directory are offered and built.
- Risks/study notes: no tricky logic beyond architecture gating; the vendor symbol is only a menu gate and does not itself build code.

## `sources/bpf-next/drivers/net/ethernet/seeq/Makefile`
Purpose: build mapping for SEEQ drivers.

- Important symbols/config: `obj-$(CONFIG_ARM_ETHER3) += ether3.o` and `obj-$(CONFIG_SGISEEQ) += sgiseeq.o`.
- Dependencies: Kconfig symbols from the same directory.
- Integration role: minimal glue from config choice to object inclusion.
- Risks/study notes: no conditional substructure or composite objects here.

## `sources/bpf-next/drivers/net/ethernet/seeq/ether3.c`
Purpose: legacy Acorn/ANT Ether3 driver for SEEQ nq8005-based cards, implementing expansion-card probe, buffer-memory self-test, interrupt-driven TX/RX, watchdog recovery, and multicast/promiscuous mode.

- Important symbols/config: bus-width probing (`ether3_probe_bus_8/16`), shared buffer helpers (`ether3_setbuffer`, `ether3_{read,write}buffer`), ring layout constants from `ether3.h`, and `ether3_netdev_ops`.
- Dependencies: Acorn expansion-card APIs (`ecard_*`), raw MMIO helpers/macros from `ether3.h`, skbuff/netdev core, and a timer for LED activity.
- Integration role: standalone netdev driver for a specific legacy bus/card family. It manages on-card SRAM directly instead of descriptor rings and uses a classic interrupt path without NAPI.
- Visible risks: `ether3_probe()` ignores the return value of `ether3_addr()` and still programs `dev_addr`, so a bad ROM read can propagate garbage; receive path does unaligned type-punning loads/stores on packet data and MAC addresses, which is brittle on stricter architectures; `ether3_setmulticastlist()` clears only `CFG1_RECVPROMISC` before ORing a new mode, so old receive-mode bits can persist.
- Study notes: TX uses 16 fixed 0x600-byte slots in card RAM, RX occupies the upper buffer range, and the driver intentionally receives CRC to work around chip behavior that can drop the last two bytes of a frame.

## `sources/bpf-next/drivers/net/ethernet/seeq/ether3.h`
Purpose: register definitions, buffer layout constants, packet header/status bits, private-state structs, and access macros for the Ether3 driver.

- Important symbols/config: `REG_*` access macros keyed off `priv(dev)->seeq`, `CFG*`/`CMD*`/`STAT*` bit definitions, TX/RX header bits, buffer layout (`TX_START/TX_END/RX_START/RX_END`), and `struct dev_priv`.
- Dependencies: assumes a local `dev` symbol for many register macros; consumed only by `ether3.c`.
- Integration role: encodes the hardware/software ABI for Ether3’s direct buffer-memory model.
- Visible risks: macro-heavy register access obscures data flow and depends on evaluation context; packet/header field constants are raw integers with little abstraction, so misuse is easy.
- Study notes: `MAX_TXED` is fixed at 16 and the private struct keeps only ring indexes plus cached register values and the LED timer.

## `sources/bpf-next/drivers/net/ethernet/seeq/sgiseeq.c`
Purpose: SGI Seeq8003 driver using HPC3 DMA rings, platform data, interrupt-driven RX/TX, timeout reset, and multicast-mode reprogramming.

- Important symbols/config: RX/TX ring sizes `SEEQ_{RX,TX}_BUFFERS=16`, `PKT_BUF_SZ=1584`, ring descriptor wrappers `sgiseeq_{rx,tx}_desc`, DMA sync helpers, `seeq_init_ring()`, `sgiseeq_rx()`, `sgiseeq_tx()`, and `sgiseeq_netdev_ops`.
- Dependencies: SGI-specific HPC3/Seeq register headers, platform data (`struct sgiseeq_platform_data`), DMA-mapping API, and Linux netdev core.
- Integration role: standalone SGI platform driver; it binds HPC DMA descriptors to the Seeq controller register model and exports a regular Ethernet netdev.
- Visible risks: TX mappings are created with `dma_map_single()` but never visibly unmapped on completion or close; `seeq_purge_ring()` frees SKBs without DMA unmapping outstanding RX/TX buffers; probe/open/tx paths do not check DMA mapping failures. Those are the main correctness issues visible in this slice.
- Study notes: the code deliberately models the hardware as a ring-based DMA NIC even though the underlying controller/HPC interface differs. Multicast/promiscuous changes force a full reset via `sgiseeq_reset()`.

## `sources/bpf-next/drivers/net/ethernet/seeq/sgiseeq.h`
Purpose: low-level register-bank layout and command/status bit definitions for the SGI Seeq8003 driver.

- Important symbols/config: `struct sgiseeq_regs` unioned register banks, receive/transmit status/command bits (`SEEQ_RSTAT_*`, `SEEQ_RCMD_*`, `SEEQ_TSTAT_*`, `SEEQ_TCMD_*`), and control bits (`SEEQ_CTRL_*`).
- Dependencies: consumed by `sgiseeq.c` and SGI platform headers.
- Integration role: hardware ABI description for Seeq register programming and status interpretation.
- Visible risks: mostly raw constant definitions; the unioned register view assumes exact hardware layout and endianness. The `multicase_high` member name appears misspelled, which is harmless but noisy.
- Study notes: the file also includes HPC timing/control bit definitions, but `sgiseeq.c` mostly uses hardcoded composite values for `pconfig`/`dconfig`.

## `sources/bpf-next/drivers/net/ethernet/sfc/Kconfig`
Purpose: Kconfig for Solarflare/Xilinx SFC Ethernet drivers and optional feature blocks.

- Important symbols/config: `SFC`, `SFC_MTD`, `SFC_MCDI_MON`, `SFC_SRIOV`, `SFC_MCDI_LOGGING`, plus sourced submenus `falcon/Kconfig` and `siena/Kconfig`.
- Dependencies: `SFC` requires `PCI` and `PTP_1588_CLOCK_OPTIONAL`, and selects `MDIO`, `CRC32`, `NET_DEVLINK`; optional symbols add `MTD`, `HWMON`, `PCI_IOV`, and `INET` constraints.
- Integration role: top-level feature matrix for the SFC stack, spanning both older SFC9100-family and EF100-family support.
- Risks/study notes: the `!(SFC=y && MTD=m)` / `!(SFC=y && HWMON=m)` guards prevent invalid built-in/module mixtures. This file is purely build/config policy.

## `sources/bpf-next/drivers/net/ethernet/sfc/Makefile`
Purpose: object composition for the SFC driver family.

- Important symbols/config: core `sfc-y` object list, optional `sfc-$(CONFIG_SFC_MTD)` and `sfc-$(CONFIG_SFC_SRIOV)` additions, plus subdirectory objects for `falcon/` and `siena/`.
- Dependencies: Kconfig symbols from `drivers/net/ethernet/sfc`.
- Integration role: declares that `sfc.o` is a composite driver spanning common code, EF10/EF100 backends, devlink/reflash support, and optional SR-IOV/MAE/TC plumbing.
- Risks/study notes: this Makefile shows the stack split clearly: EF100 support is not a separate module, it is part of `sfc.o`.

## `sources/bpf-next/drivers/net/ethernet/sfc/bitfield.h`
Purpose: generic little-endian bitfield packing/unpacking layer for Solarflare register and descriptor formats up to 128 bits wide.

- Important symbols/config: little-endian container types `efx_{d,q,o}word_t`, extraction macros `EFX_{D,Q,O}WORD_FIELD*`, population macros `EFX_POPULATE_*`, in-place setters `EFX_SET_*`, and mask helpers `EFX_MASK{32,64}`.
- Dependencies: endian conversion helpers, `BITS_PER_LONG`, and field descriptor macros of the form `FIELD_LBN` / `FIELD_WIDTH`.
- Integration role: shared ABI tooling across the SFC driver; it abstracts register/DMA layout handling so higher-level code can define symbolic fields instead of manual shifts.
- Visible risks: macro usage is dense and side-effect-prone if callers pass expressions with repeated evaluation costs; `EFX_INSERT_FIELDS_NATIVE` is fixed to 19 field/value pairs, which is powerful but rigid and hard to debug.
- Study notes: 64-bit and 32-bit implementations are selected by `BITS_PER_LONG` for efficiency, but the wire/storage representation remains little-endian throughout. The header is foundational for descriptor correctness and worth reading alongside any specific register-field definition headers.
