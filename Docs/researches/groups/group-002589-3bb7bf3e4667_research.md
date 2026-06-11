## `sources/bpf-next/drivers/net/ethernet/microchip/encx24j600.c`
- Purpose: SPI Ethernet MAC/PHY driver for the Microchip ENCX24J600. It owns probe/remove, netdev lifecycle, IRQ handling, TX/RX paths, link control, MAC address programming, and a small ethtool surface.
- Important symbols/config: `struct encx24j600_priv` is the runtime state hub; SRAM layout is hardcoded with `ENC_TX_BUF_START`, `ENC_RX_BUF_START`, `ENC_SRAM_SIZE`; RX filter modes are `RXFILTER_NORMAL/MULTI/PROMISC`; debug logging is controlled by module param `debug` and `msg_enable`.
- Dependencies: Linux netdev/ethtool/SPI/regmap APIs, kthread worker APIs, and hardware definitions from `encx24j600_hw.h`. Raw SPI transfers delegate to `regmap_encx24j600_spi_read/write()` and register/PHY access depends on `ctx.regmap`/`ctx.phymap`.
- Integration role: `encx24j600_spi_probe()` allocates the netdev, initializes regmap-backed context, resets hardware, starts a kthread worker, reads the chip MAC, installs `net_device_ops`/`ethtool_ops`, and registers the interface. Data path is split between IRQ-side completion/RX dispatch and worker-thread TX/RX-filter programming.
- Risks: `encx24j600_tx_complete()` uses `BUG()` if `tx_skb` is unexpectedly NULL; `stop()` frees IRQ but does not visibly call `encx24j600_hw_disable()`, so shutdown relies on external reset/open behavior; `tx_skb` is a single outstanding packet slot, so queueing assumptions are strict; autoneg wait is a busy loop with `cpu_relax()`; stats and state updates mix IRQ, worker, and mutex contexts.
- Study notes: Follow the control flow `probe -> hw_reset -> hw_init -> open -> irq/worker paths`. Pay attention to how RX packet metadata (`struct rsv`) drives ring advancement and how link mode changes require hardware disabled state.

## `sources/bpf-next/drivers/net/ethernet/microchip/encx24j600_hw.h`
- Purpose: Hardware contract header for ENCX24J600/ENC424J600-class parts. It defines SPI opcodes, banked/unbanked register numbers, bitfields, PHY registers, SRAM sizing constants, and the RX status vector layout.
- Important symbols/config: `struct encx24j600_context` wraps `spi`, `regmap`, `phymap`, a mutex, and current bank; register helpers like `BANK_SELECT()`, `RCR()`, `WCR()`, `BFS()`, `BFC()` encode command formats; `struct rsv` plus `RSV_GETBIT()` describe RX completion metadata; `ENCX24J600_DEV_ID`, `MAX_FRAMELEN`, `SRAM_SIZE`, `PHANA_DEFAULT` are key initialization constants.
- Dependencies: Requires SPI/regmap infrastructure and exports prototypes for `devm_regmap_init_encx24j600()` plus raw SPI read/write helpers that the C driver expects to exist elsewhere.
- Integration role: This header is the only visible source of register addresses and bit meanings used throughout `encx24j600.c`; it also encodes ABI-like layout constraints for `struct rsv` and descriptor/status interpretation.
- Risks: Many values are magic constants from the datasheet/errata, so mistakes here would corrupt all driver behavior; there are overlapping sizing constants (`ENC_SRAM_SIZE` in C file vs `SRAM_SIZE` here) that must stay consistent; the RX buffer comments mention one chip variant while the driver names another, so readers should verify part-family assumptions carefully.
- Study notes: Group the file mentally into opcode encoding, bank/register maps, register bits, PHY bits, and RX status decoding. The driver frequently subtracts/compares against `SRAM_SIZE`, `ENC_RX_BUF_START`, and `MAX_FRAMELEN`, so those constants are worth memorizing.

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/Kconfig`
- Purpose: Adds the `CONFIG_FDMA` build option for Microchip’s common Frame DMA support layer.
- Important symbols/config: `config FDMA` is a `bool`, visible as `"FDMA API"` only under `COMPILE_TEST`; help text positions it as shared infrastructure for “multiple Microchip switchcores.”
- Dependencies: Pure Kconfig metadata; actual object selection happens in the adjacent `Makefile`.
- Integration role: Gates whether the reusable FDMA helper library is built at all.
- Risks: No dependency constraints beyond `COMPILE_TEST` visibility are shown, so consumers must express their own `depends on/select` rules elsewhere.
- Study notes: This is infrastructure, not a driver entry. Its main value is documenting intended reuse scope.

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/Makefile`
- Purpose: Build wiring for the FDMA helper library.
- Important symbols/config: `obj-$(CONFIG_FDMA) += fdma.o` and `fdma-y += fdma_api.o` build a single composite object from `fdma_api.c` when `CONFIG_FDMA=y`.
- Dependencies: Controlled entirely by `CONFIG_FDMA`.
- Integration role: Makes the FDMA API available as one reusable kernel object for other Microchip Ethernet/switch drivers.
- Risks: Only `fdma_api.o` is included, so any future split helpers must be added here or they will silently not build.
- Study notes: This confirms the subsystem is currently tiny and intentionally library-like.

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/fdma_api.c`
- Purpose: Implements reusable descriptor/control-block setup and memory allocation helpers for Microchip Frame DMA engines.
- Important symbols/config: `__fdma_db_add()` and `__fdma_dcb_add()` are the core builders; `fdma_dcbs_init()` prepopulates all DCBs/DBs; `fdma_alloc_coherent()`/`fdma_alloc_phys()` choose DMA-coherent versus plain physical-backed allocation; `fdma_get_size()` and `fdma_get_size_contiguous()` compute required backing size.
- Dependencies: Uses structures/callbacks from `fdma_api.h`, kernel DMA allocators, `virt_to_phys()`, and alignment helpers. It depends on caller-supplied `fdma->ops.dataptr_cb` and `nextptr_cb`.
- Integration role: This is a generic setup layer, not a packet engine by itself. Drivers instantiate `struct fdma`, define address-calculation callbacks, allocate backing memory, then use these helpers to build the hardware-visible DCB/DB ring.
- Risks: `fdma_get_size()` only accounts for DCB storage, while `fdma_get_size_contiguous()` includes DB payload backing; callers must choose correctly. `fdma_alloc_phys()` uses `virt_to_phys()` on `kzalloc()` memory, which is only appropriate for hardware/architectures where that is valid for the intended DMA model. No cache-management or teardown state reset is done here.
- Study notes: Read this together with the header comments on descriptor layout. The split between “generic builder” and “callback-provided address math” is the main design idea.

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/fdma_api.h`
- Purpose: Public API and data model for the Microchip FDMA helper layer.
- Important symbols/config: `struct fdma_db`, `struct fdma_dcb`, `struct fdma_ops`, and `struct fdma` define the abstraction; bitfield macros like `FDMA_DCB_INFO_*` and `FDMA_DCB_STATUS_*` encode hardware descriptor words; inline helpers cover ring navigation, completion checks, length extraction, nextptr/dataptr address derivation, and “contiguous XDP-capable layout” address formulas.
- Dependencies: Linux DMA/types headers and `XDP_PACKET_HEADROOM` from networking headers. Function declarations match the implementations in `fdma_api.c`.
- Integration role: This is the ABI-like contract consumers program against. It standardizes descriptor structure shape and the minimal operations required for multiple switchcore drivers to share setup logic.
- Risks: `FDMA_DB_MAX` is fixed at 15 and baked into `struct fdma_dcb`; callers must ensure `n_dbs` never exceeds that. `fdma_dcb_is_reusable()` relies on `db_index != n_dbs`, so callers must manage `db_index` carefully. The contiguous dataptr helpers assume DCBs and buffers share one contiguous allocation and that XDP headroom is desired.
- Study notes: The header comment diagram is central. Treat the inline helpers as the normal control surface and the exported functions as bulk initialization/allocation helpers.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ethtool.c`
- Purpose: Implements ethtool support for LAN743x, including EEPROM/OTP access, stats/strings/register dumps, RSS configuration, timestamp capability reporting, EEE, link settings, pause params, and WOL management.
- Important symbols/config: EEPROM/OTP magic values (`LAN743X_EEPROM_MAGIC`, `LAN743X_OTP_MAGIC`), size caps for standard versus “HS” devices, `lan743x_hs_syslock_acquire/release()` for serialized HS register access, large static arrays describing stats strings and register IDs, and `lan743x_ethtool_ops` as the exported ops table.
- Dependencies: Relies heavily on CSR accessors and adapter fields from `lan743x_main.h`, phylink ethtool helpers, PCI naming, and `readx_poll_timeout()` for busy polling. HS paths use the system lock to serialize accesses to shared Hearthstone resources.
- Integration role: This file is the user-visible diagnostics/control plane for the driver. It exposes persistent storage access, runtime counters, RSS steering/key state, timestamping capabilities, and power-management knobs to standard tooling.
- Risks: OTP writes are destructive and only guarded by a magic number check; private flags are written as a raw `adapter->flags` assignment, so ethtool can overwrite unrelated flag bits visible in this file; HS lock handling is subtle and early-return paths must be audited carefully; polling/timeout behavior varies between legacy and HS accessors.
- Study notes: The file naturally splits into four areas: storage access, stats/register reporting, RSS configuration, and link/PM ethtool glue. Compare the standard and `hs_` codepaths to understand how PCI11x1x support was layered in.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_ethtool.h`
- Purpose: Shared ethtool-facing definitions for LAN743x register dump indexing and ops export.
- Important symbols/config: `LAN743X_ETH_REG_VERSION`, enum indices for common CSR dump slots (`ETH_*`) and SGMII register dump slots (`ETH_SR_*`, `ETH_VR_*`), and `extern const struct ethtool_ops lan743x_ethtool_ops`.
- Dependencies: Includes Linux ethtool types and is consumed by both main driver code and ethtool implementation.
- Integration role: Defines the stable order/meaning of register dump entries returned by `get_regs()`, especially the split between common CSRs and optional SGMII MMD registers.
- Risks: Enum ordering is part of the effective userspace dump ABI for this driver version; insertions must preserve expectations or bump the version.
- Study notes: Read alongside `lan743x_common_regs()` and `lan743x_sgmii_regs()` to map enum slots to actual hardware reads.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_main.c`
- Purpose: Core LAN743x PCI Ethernet driver. It handles PCI bring-up/teardown, CSR access/reset, interrupt topology, MDIO and SGMII operations, MAC/RFE/DMAC initialization, TX/RX rings and NAPI, phylink integration, PTP hooks, netdev operations, and suspend/resume WOL behavior.
- Important symbols/config: Device-family branching centers on `is_pci11x1x_chip()` and `adapter->is_pci11x1x`; interrupt routing is built around `struct lan743x_vector` flags and `lan743x_intr_open()`; TX/RX ring management lives in `lan743x_tx_*` and `lan743x_rx_*`; phylink/SGMII setup uses `lan743x_phylink_*` helpers and `sgmii_lsd`; suspend/WOL logic is in `lan743x_pm_*`.
- Dependencies: Uses extensive register/macro definitions from `lan743x_main.h`, ethtool ops from `lan743x_ethtool.h`, Linux PCI/netdev/phylink/MDIO/NAPI/DMA/PTP APIs, and visible helper modules such as `lan743x_ptp_*` and `lan743x_gpio_init()` that are declared elsewhere.
- Integration role: This is the primary implementation file for both classic LAN7430/7431 and newer PCI11x1x variants. It bridges OS abstractions to hardware blocks: CSR, DMA, FIFO, MAC, filter engine, PHY/SGMII, timestamping, power management.
- Risks: The file is concurrency-heavy: IRQ handlers, NAPI, queue stop/wake, DMA ownership bits, and phylink callbacks all interact. There are many variant-specific branches and magic register sequences, especially around interrupt auto-set/clear and SGMII/HS access. RX multi-buffer assembly is subtle and must maintain skb/fragments and extension descriptors correctly. Error unwinding is long and easy to regress.
- Study notes: A productive reading order is `probe -> pci/csr init -> hardware_init -> mdiobus/phylink setup -> netdev_open -> intr/rx/tx open -> xmit/rx poll -> close/suspend`. Separate “LAN743x classic” from “PCI11x1x HS/SGMII” behavior while reading; many helpers exist solely for that split.

## `sources/bpf-next/drivers/net/ethernet/microchip/lan743x_main.h`
- Purpose: Master hardware/interface header for the LAN743x driver. It defines device IDs, CSR offsets and bitfields, DMA descriptor formats, interrupt/vector flags, driver-private structs, queue sizing, and exported helper prototypes.
- Important symbols/config: `struct lan743x_adapter` is the core object tying together PCI, phylink, PTP, GPIO, queues, and variant flags; `struct lan743x_tx`/`struct lan743x_rx` plus descriptor structs define the ring ABI; huge register/mask sets cover MAC, RFE, SGMII, PTP, DMA, OTP/EEPROM, and stats; compile-time constants like `LAN743X_USED_RX_CHANNELS`, `PCI11X1X_USED_TX_CHANNELS`, `LAN743X_TX_RING_SIZE`, and `LAN743X_MAX_FRAME_SIZE` shape runtime behavior.
- Dependencies: Includes phylink/PHY/PTP headers and expects implementation across multiple C files. Inline-like macros encode much of the driver’s hardware protocol.
- Integration role: This header is the shared vocabulary for the entire LAN743x subsystem. It exposes the effective hardware ABI to all implementation files, especially descriptor layouts and register semantics.
- Risks: Any macro error here propagates everywhere. Several structures and flags have implicit invariants that the C code depends on, such as descriptor spacing/alignment, queue counts, interrupt flag meanings, and variant maximums. Users of `adapter->flags` must avoid clobbering unrelated bits because the same field carries multiple meanings.
- Study notes: Focus first on `struct lan743x_adapter`, TX/RX descriptor bits, interrupt flag meanings, and the register families actually used in `lan743x_main.c`/`lan743x_ethtool.c`. The header is broad; not every defined register is exercised in the visible code.
