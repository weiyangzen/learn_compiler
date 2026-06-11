## `sources/bpf-next/drivers/net/ethernet/smsc/smc91x.h`
- Purpose: hardware definition and access layer for legacy SMSC 91C9x/91C1xx Ethernet chips. It centralizes register offsets/bitfields, platform-specific MMIO access rules, and the driver-private `struct smc_local`.
- Important symbols/configuration: `SMC_in{b,w,l}` / `SMC_out{b,w,l}` abstract bus width and endianness; `SMC_REG()` and banked register macros (`TCR_REG`, `RCR_REG`, `MMU_CMD_REG`, `MII_REG`) encode the LAN91x bank-switching model; `SMC_PUSH_DATA` / `SMC_PULL_DATA` implement FIFO transfers with alignment handling; `SMC_MUST_ALIGN_WRITE()` forces 32-bit writes on fragile buses; `struct smc_local` stores DMA, GPIO, PHY/MII, queued TX skb, bus shift/alignment, and platform data.
- Dependencies: Linux net core types (`sk_buff`, `net_device`, `mii_if_info`), DMA engine APIs on PXA, GPIO descriptors, and architecture-specific MMIO helpers. Behavior changes heavily under `CONFIG_ARM`, `CONFIG_ATARI`, `CONFIG_COLDFIRE`, and `CONFIG_ARCH_PXA`.
- Integration role: this header is effectively part of the driver implementation, not a generic ABI header. Driver C files are expected to use these macros rather than raw `readl`/`writew`, because banking, bus width fallback, and special alignment workarounds live here.
- Risks: macro-heavy design hides side effects and assumes caller locals like `lp`, `ioaddr`, sometimes `dev`; unsupported access paths hard-stop with `BUG()`. PXA DMA helpers busy-wait in IRQ context and rely on exact alignment/fallback behavior. Subtle bank/register mixups can corrupt state, especially where 8/16/32-bit access share overlapping register words.
- Study notes: follow the banked register groups first, then the `SMC_GET_*`/`SMC_SET_*` helpers, then the ARM/PXA special cases. The interesting design point is that data path correctness depends as much on bus quirks as on Ethernet logic.

## `sources/bpf-next/drivers/net/ethernet/smsc/smsc911x.c`
- Purpose: platform-driver implementation for SMSC LAN911x/LAN921x/LAN922x/LAN9250 chips, covering probe/remove, register access, PHY/MDIO, NAPI RX, TX FIFO handling, EEPROM/ethtool, power management, and device-specific workarounds.
- Important symbols/configuration: `struct smsc911x_data` is the driver state; `struct smsc911x_ops` selects normal vs shifted register access; `smsc911x_reg_read/write` serialize MMIO with `dev_lock`; `smsc911x_mac_read/write` serialize indirect MAC CSR access with `mac_lock`; `smsc911x_probe_config()` consumes firmware properties such as `reg-io-width`, `reg-shift`, `smsc,irq-active-high`, `smsc,irq-push-pull`, and PHY forcing flags; `generation` gates chip-family workarounds.
- Dependencies: Linux platform bus, regulator and clock frameworks, runtime PM, GPIO descriptors, PHYLIB/MDIO, NAPI, ethtool, OF/ACPI/property APIs. Register constants and debug hooks come from the local `smsc911x.h`.
- Integration role: this is the operational core for the SMSC911x family. It maps firmware/platform description into bus access mode, validates chip identity with `BYTE_TEST` and `ID_REV`, manages runtime power, exposes a `net_device`, and mediates between MAC/PHY state and Linux networking callbacks.
- Risks: many operations depend on polling loops with short fixed timeouts (`MAC_CSR_CMD`, EEPROM, reset, IRQ self-test). Older chip revisions require deferred multicast/MAC updates while RX is stopped, which is easy to break. Open/stop paths tightly couple IRQ allocation, PHY connect/disconnect, NAPI, and runtime PM. Several paths assume hardware-specific read-after-write quirks and will fail noisily or return invalid data if ordering changes.
- Study notes: read in this order: register access abstraction, reset/init path (`smsc911x_init`, `smsc911x_soft_reset`), MDIO/PHY setup, IRQ/NAPI RX flow, TX path, then probe/open/stop. The file’s main theme is “family support via workarounds,” not a clean generic NIC core.

## `sources/bpf-next/drivers/net/ethernet/smsc/smsc911x.h`
- Purpose: local hardware header for the LAN911x/LAN921x family. It defines chip IDs, register offsets, bitfields, debug/logging macros, and a few integration hooks used by `smsc911x.c`.
- Important symbols/configuration: chip IDs (`LAN9115`…`LAN9250`, `LAN89218`), FIFO thresholds, `SMSC_NAPI_WEIGHT`, `USE_PHY_WORK_AROUND`, logging macros `SMSC_WARN`/`SMSC_TRACE`, lock assertion macro `SMSC_ASSERT_MAC_LOCK`, the full register map (`INT_STS`, `HW_CFG`, `PMT_CTRL`, `MAC_CSR_CMD`, `MII_ACC`, etc.), and hook macros `SMSC_INITIALIZE()` / `smsc_get_mac(dev)`.
- Dependencies: generic kernel headers for PHY register definitions via `<linux/smscphy.h>` and any arch override via `CONFIG_SMSC911X_ARCH_HOOKS`.
- Integration role: this header gives `smsc911x.c` its entire MMIO/CSR vocabulary and compile-time behavior switches. The hook macros allow architecture code to extend init or override MAC sourcing without editing the driver core.
- Risks: `USE_PHY_WORK_AROUND` is compile-time and pulls in an intrusive loopback/reset validation path during init. Debug behavior is also compile-time via `USE_DEBUG`, so diagnostics vary by build. Hook macros can alter behavior non-locally.
- Study notes: use it as a register map alongside `smsc911x.c`; nearly every magic constant in the driver resolves here.

## `sources/bpf-next/drivers/net/ethernet/smsc/smsc9420.c`
- Purpose: PCI driver for the SMSC LAN9420, implementing DMA ring management, PHY/MDIO access, NAPI RX, PCI interrupt handling, EEPROM access, ethtool hooks, suspend/resume, and netdev lifecycle.
- Important symbols/configuration: `struct smsc9420_pdata` holds PCI/netdev state plus RX/TX rings and MII bus; `struct smsc9420_dma_desc` is the hardware descriptor format; `smsc9420_alloc_{tx,rx}_ring`, `smsc9420_free_{tx,rx}_ring`, `smsc9420_hard_start_xmit`, `smsc9420_rx_poll`, and `smsc9420_complete_tx` form the data path; `smsc9420_check_mac_address` and EEPROM helpers handle persistent config; `smsc9420_open` does a software IRQ self-test before enabling traffic.
- Dependencies: PCI core, coherent DMA APIs, NAPI, PHYLIB/MDIO, VLAN helpers, ethtool, runtime PM-style suspend/resume helpers through PCI/device PM. Register meanings come from `smsc9420.h`.
- Integration role: compared with the FIFO-based 911x driver, this one is a classic descriptor-DMA PCI NIC. It owns BAR mapping, descriptor allocation in coherent memory, and explicit RX/TX DMA engine control.
- Risks: descriptor ownership/state is manual and ring cleanup assumes invariants enforced by `BUG_ON`. RX checksum handling consumes an extra 2-byte trailer from hardware. TX queue stopping logic relies on exact head/tail math. Suspend/resume reuses `smsc9420_open()` on resume, which the file itself labels as “gross” and legacy-feeling.
- Study notes: start with `smsc9420_pdata`, descriptor/ring helpers, then ISR/NAPI, then open/stop, then probe/remove. Contrast it with `smsc911x.c`: 9420 is much more DMA-ring oriented and much less indirect-MAC-register oriented.

## `sources/bpf-next/drivers/net/ethernet/smsc/smsc9420.h`
- Purpose: local register/descriptor definition header for the LAN9420 PCI driver.
- Important symbols/configuration: ring sizes (`TX_RING_SIZE`, `RX_RING_SIZE`), interrupt deassertion timer, BAR index, endian offset for duplicated register windows, EEPROM size/magic, DMA controller registers (`BUS_MODE`, `DMAC_STATUS`, `DMAC_CONTROL`, `DMAC_INTR_ENA`), descriptor bitfields (`TDES*`, `RDES*`), MAC registers (`MAC_CR`, `MII_ACCESS`, `FLOW`, `COE_CR`), and system registers (`INT_CFG`, `GPIO_CFG`, `E2P_CMD`).
- Dependencies: generic kernel `BIT()` and networking constants such as `VLAN_ETH_FRAME_LEN` and `NET_IP_ALIGN`.
- Integration role: this header defines the complete hardware contract for `smsc9420.c`, including both MMIO layout and descriptor format semantics.
- Risks: endian handling depends on selecting the alternate register window via `LAN9420_CPSR_ENDIAN_OFFSET`; descriptor bit interpretation is low-level and easy to misuse if head/tail ownership rules change.
- Study notes: keep it beside the C file while tracing bring-up. The split between DMAC registers, MAC registers, and descriptor bits mirrors the structure of the driver logic.

## `sources/bpf-next/drivers/net/ethernet/socionext/Kconfig`
- Purpose: Kconfig menu for Socionext Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_SOCIONEXT` is the vendor menu gate; `SNI_AVE` enables the UniPhier AVE driver and selects `MFD_SYSCON` and `PHYLIB`; `SNI_NETSEC` enables the Synquacer NETSEC driver and selects `PHYLIB`, `PAGE_POOL`, and `MII`.
- Dependencies: each driver has SoC/firmware gating via `ARCH_UNIPHIER` or `ARCH_SYNQUACER`, `COMPILE_TEST`, `OF`, and `HAS_IOMEM`.
- Integration role: this is the build-time switchboard that exposes `netsec.c` and any sibling Socionext drivers to kernel configuration.
- Risks: `SNI_NETSEC` hard-selects `PAGE_POOL`, which is essential because the implementation uses page-pool-backed RX buffers and XDP. `OF` is mandatory even though the driver later contains ACPI paths, so actual build exposure is narrower than the code’s runtime probing logic suggests.
- Study notes: the mismatch between `SNI_NETSEC`’s `depends on ... && OF` and the source file’s ACPI support is worth remembering.

## `sources/bpf-next/drivers/net/ethernet/socionext/Makefile`
- Purpose: per-directory object selection for Socionext Ethernet drivers.
- Important symbols/configuration: `obj-$(CONFIG_SNI_AVE) += sni_ave.o` and `obj-$(CONFIG_SNI_NETSEC) += netsec.o`.
- Dependencies: entirely driven by the Kconfig symbols above.
- Integration role: binds Kconfig choices to actual compilation units.
- Risks: none in logic; the main study point is simply that `netsec.c` is only built when `CONFIG_SNI_NETSEC` is enabled.
- Study notes: use together with Kconfig to understand why `netsec.c` may be present in source but absent from a given build.

## `sources/bpf-next/drivers/net/ethernet/socionext/netsec.c`
- Purpose: platform Ethernet driver for Socionext NETSEC on Synquacer-class hardware. It combines MDIO/GMAC control, descriptor DMA, NAPI RX/TX, page-pool-backed buffers, XDP, runtime PM, firmware/EEPROM microcode loading, and OF/ACPI probing.
- Important symbols/configuration: `struct netsec_priv` is the central state; `struct netsec_desc_ring` and `struct netsec_de` define software and hardware descriptor rings; `netsec_reset_hardware()` loads microcode from EEPROM-mapped memory and programs descriptor bases; `netsec_start_gmac()` / `netsec_stop_gmac()` control GMAC state; `netsec_process_rx()` and `netsec_clean_tx_dring()` are the NAPI data path; `netsec_xdp_*` functions add XDP pass/drop/redirect/tx support; `netsec_et_set_coalesce()` directly programs RX/TX interrupt moderation registers.
- Dependencies: platform bus, OF/ACPI/property APIs, PHYLIB and MDIO, page_pool, XDP/BPF, NAPI/GRO, runtime PM, clocks, DMA mapping, and checksum helpers. Build-time dependency on `PAGE_POOL` in Kconfig matches actual usage.
- Integration role: this is a modern SoC NIC driver, unlike the older SMSC files. It bridges firmware-described hardware resources, microengine command buffers stored in EEPROM-mapped memory, Linux PHY management, and fast-path page_pool/XDP packet handling.
- Risks: open/close and XDP setup stop and restart the device, so feature toggles are disruptive. Hardware reset depends on external microcode regions being present and readable from EEPROM-described addresses. TX cleanup updates `tx_packets` by cleaned descriptor count, which matches the driver’s one-descriptor-per-packet assumption. RX replenishment allocates replacement buffers before handing packets up; allocation pressure can stall progress. ACPI and OF probe paths diverge materially in PHY setup.
- Study notes: read in this order: register/descriptor definitions, MDIO/GMAC helpers, ring setup/reset, RX/TX NAPI path, XDP path, then OF/ACPI probe. The most distinctive parts are microcode loading and the RX page_pool/XDP integration.
