## `sources/bpf-next/drivers/net/ieee802154/ca8210.c`
- Purpose: SPI SoftMAC driver for Cascoda CA-8210, bridging the chip’s proprietary SAP/API messages into Linux `ieee802154_hw` ops and an optional debugfs test interface.
- Important symbols/config: `struct ca8210_priv` is the runtime hub; `cascoda_api_downstream/upstream` abstract message transport; `link_to_linux_err()` maps 802.15.4 status codes to errno; `tdme_*`, `mlme_*`, `hwme_*`, and `mcps_*` helpers encode device protocol details; `ca8210_phy_ops` exposes Linux MAC/PHY operations.
- Dependencies/integration: Uses SPI async I/O, GPIO reset/IRQ lines, completions, workqueues, `mac802154`/`cfg802154` APIs, DT properties (`extclock-enable`, `extclock-freq`, `extclock-gpio`), optional debugfs, and clock-provider registration for exported external clocking.
- Risks/study notes: Heavy async statefulness (`sync_command_response`, retry counters, completions, IRQ-driven RX) makes race analysis important; RX/TX paths mix protocol parsing with Linux skb handling; reset/wakeup sequencing is critical; test interface bypasses normal networking and is useful for protocol study but adds another message path to audit.

## `sources/bpf-next/drivers/net/ieee802154/cc2520.c`
- Purpose: SPI driver for TI CC2520 802.15.4 hardware, implementing direct register/RAM/FIFO access plus IRQ-driven RX/TX completion for `mac802154`.
- Important symbols/config: `struct cc2520_private` owns the shared SPI buffer, GPIOs, TX completion state, and promiscuous/amplifier flags; helpers like `cc2520_cmd_strobe()`, `cc2520_write_register()`, `cc2520_write_ram()`, `cc2520_{read,write}_{rx,tx}fifo()` are the low-level device ABI.
- Dependencies/integration: Relies on SPI sync transfers, GPIO descriptors (`fifo`, `cca`, `fifop`, `sfd`, `reset`, `vreg`), workqueue-based `fifop` RX handling, SFD IRQ for TX completion, and `ieee802154_ops` registration; `amplified` device property switches CC2591-specific RF setup and power tables.
- Risks/study notes: RX CRC/LQI interpretation changes in promiscuous mode; TX waits on IRQ completion and depends on `is_tx` spinlock discipline; `cc2520_hw_init()` encodes many datasheet magic values, especially for amplifier support, so hardware bring-up work should trace those register writes first.

## `sources/bpf-next/drivers/net/ieee802154/fakelb.c`
- Purpose: Minimal software loopback pseudo-radio for IEEE 802.15.4, forwarding transmitted frames to other active fake PHYs on the same page/channel.
- Important symbols/config: `struct fakelb_phy` stores channel/page/suspend state; global `fakelb_phys` and `fakelb_ifup_phys` lists model registered and active radios; `fakelb_ops` implements a tiny async TX/start/stop/channel API.
- Dependencies/integration: Platform-driver based, allocates `ieee802154_hw` instances, advertises many channel pages, and uses `ieee802154_rx_irqsafe()` / `ieee802154_xmit_complete()` to behave like a driver without real hardware.
- Risks/study notes: No realistic filtering, timing, RSSI/LQI, ACK, or hardware error model; global lists plus manual locking are simple but not feature-rich; marked deprecated in favor of `mac802154_hwsim`, so it is mostly useful as a historical/reference implementation.

## `sources/bpf-next/drivers/net/ieee802154/mac802154_hwsim.c`
- Purpose: Richer IEEE 802.15.4 software simulator that models radios, per-radio PIB/filter state, logical links (“edges”), and a generic-netlink control plane.
- Important symbols/config: `struct hwsim_phy`, `struct hwsim_pib`, `struct hwsim_edge`, and `struct hwsim_edge_info` define the simulation model; `hwsim_update_pib()` and `hwsim_hw_receive()` implement filtering/state transitions; `hwsim_genl_family` exposes radio/edge CRUD and LQI control.
- Dependencies/integration: Uses `ieee802154_hw`, RCU for PIB/edge updates, global radio list under mutex, generic netlink multicast notifications, and a platform device to seed initial radios.
- Risks/study notes: Concurrency is the main complexity: RCU list walks, edge mutation, and radio deletion paths deserve careful review; filtering intentionally simulates only part of 802.15.4 semantics; multicast/genl API is the external ABI surface for test tooling.

## `sources/bpf-next/drivers/net/ieee802154/mac802154_hwsim.h`
- Purpose: Public command/attribute definitions for the `mac802154_hwsim` generic-netlink interface.
- Important symbols/config: Enumerates `MAC802154_HWSIM_CMD_*`, `MAC802154_HWSIM_ATTR_*`, and `MAC802154_HWSIM_EDGE_ATTR_*`, defining the control-plane ABI for radios and edges.
- Dependencies/integration: Included by the simulator implementation and implicitly by any user space that wants to manage simulated radios over netlink.
- Risks/study notes: The visible `#define MAC802154_HWSIM_CMD_MAX (__MAC802154_HWSIM_MAX - 1)` references `__MAC802154_HWSIM_MAX`, but this file defines `__MAC802154_HWSIM_CMD_MAX`; that looks like a typo or at least a header-level correctness point to verify in builds.

## `sources/bpf-next/drivers/net/ieee802154/mcr20a.c`
- Purpose: SPI/regmap-based driver for the NXP MCR20A, with asynchronous IRQ/state-machine handling for TX, RX, CCA, filtering, and PHY configuration.
- Important symbols/config: `struct mcr20a_local` prebuilds multiple SPI messages for TX/RX/IRQ paths; `mcr20a_dar_regmap` and `mcr20a_iar_regmap` model direct vs. indirect register spaces; `mcr20a_phy_init()` and `mcr20a_hw_setup()` contain most hardware policy.
- Dependencies/integration: Uses SPI, regmap, GPIO reset, IRQ, `ieee802154_ops`, and register definitions from `mcr20a.h`; supports channel, TX power, CCA mode/ED level, address filtering, and promiscuous mode via Linux PHY APIs.
- Risks/study notes: Driver flow is callback-heavy and sequence-sensitive (`SEQIRQ`, RX/TX completion, IRQ clearing, re-enter RX); much of bring-up is magic-value programming from silicon docs; async regmap/SPI mixing means ordering bugs are a plausible failure mode.

## `sources/bpf-next/drivers/net/ieee802154/mcr20a.h`
- Purpose: Register map and bitfield header for the MCR20A direct and indirect register spaces.
- Important symbols/config: Defines DAR/IAR register addresses, IRQ bits, PHY control masks, source-address-match controls, frame-filter bits, power/clock fields, and other hardware constants consumed by `mcr20a.c`.
- Dependencies/integration: Pure hardware ABI layer for the MCR20A driver; regmap accessors in the `.c` file depend on these constants matching the device specification exactly.
- Risks/study notes: Large hardware header with many shift/mask relationships; small definition mistakes here would silently corrupt register programming. It also contains at least one visibly suspicious token, `BIT(AR_ANT_AGC_CTRL_ANTX_SHIFT)`, worth verifying because the `AR_...` symbol is not defined in this file.

## `sources/bpf-next/drivers/net/ieee802154/mrf24j40.c`
- Purpose: SPI/regmap driver for Microchip MRF24J40-family 802.15.4 radios, including TX FIFO writes, RX FIFO reads, interrupt handling, filtering, CCA, CSMA, and optional module-specific RF setup.
- Important symbols/config: `struct mrf24j40` caches SPI message templates for TX/RX/IRQ; split short/long regmaps model the device’s two register spaces; `mrf24j40_hw_init()` performs datasheet init; `mrf24j40_phy_setup()` publishes supported Linux PHY capabilities.
- Dependencies/integration: Uses SPI, regmap, IRQ, `ieee802154_ops`, DT/spi IDs for module variants (`MRF24J40`, `MA`, `MC`), and asynchronous SPI callbacks to sequence TX trigger and RX buffer reads.
- Risks/study notes: RX handling temporarily disables on-air reception via `BBREG1` while draining the FIFO, so ordering around interrupts matters; `ed()` is explicitly stubbed; long-register writes require a custom regmap bus helper because the wire format is nonstandard.

## `sources/bpf-next/drivers/net/ifb.c`
- Purpose: Intermediate Functional Block virtual netdevice for redirecting/shaping traffic, mainly to apply qdiscs and policies to redirected ingress traffic.
- Important symbols/config: `struct ifb_q_private` owns per-queue receive/transmit skb queues, tasklet, and per-queue stats; `ifb_xmit()` enqueues redirected skb objects; `ifb_ri_tasklet()` reinjects them via `dev_queue_xmit()` or `netif_receive_skb()`.
- Dependencies/integration: Integrates with the generic netdevice stack, ethtool stats, rtnl link creation (`kind = "ifb"`), packet scheduling, and netfilter ingress/egress skip flags; module parameter `numifbs` creates legacy one-queue instances at init.
- Risks/study notes: Reinjection logic intentionally manipulates classifier/netfilter state to avoid loops; queue/tasklet synchronization and dropped-packet accounting are the key behaviors to study; this is not 802.15.4-specific and serves as a virtual traffic-shaping device.

## `sources/bpf-next/drivers/net/ipa/Kconfig`
- Purpose: Kconfig entry for Qualcomm IPA support.
- Important symbols/config: `CONFIG_QCOM_IPA` is tristate; depends on networking, Qualcomm shared-memory/remoteproc/AOSS QMP/interconnect support, and selects `QCOM_MDT_LOADER`, `QCOM_SCM`, and `QCOM_QMI_HELPERS`.
- Dependencies/integration: Ties the IPA driver into the Qualcomm platform stack and documents that its built-in/module state must match `QCOM_Q6V5_COMMON`.
- Risks/study notes: This file is the build-time contract; dependency mismatches or unmet Qualcomm support blocks the entire IPA subtree regardless of source correctness.

## `sources/bpf-next/drivers/net/ipa/Makefile`
- Purpose: Build manifest for the Qualcomm IPA driver and its per-version data/register backends.
- Important symbols/config: `IPA_REG_VERSIONS`, `GSI_REG_VERSIONS`, and `IPA_DATA_VERSIONS` drive generated object lists; `ipa-y` aggregates core transport/control files plus versioned `reg/` and `data/` objects into `ipa.o`.
- Dependencies/integration: Build composition shows the IPA driver is split into generic logic (`ipa_main`, `gsi`, `ipa_qmi`, etc.) and version-specific tables/regs selected at compile time.
- Risks/study notes: Version lists are a maintenance hotspot; missing a new version in one list but not the others would produce incomplete support even if source files exist.

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v3.1.c`
- Purpose: Static SoC description for IPA v3.1, defining endpoint topology, resource-group limits, local memory layout, interconnect budgets, and power/QSB data.
- Important symbols/config: `ipa_gsi_endpoint_data[]` maps logical IPA endpoints to GSI EE/channel/endpoint IDs and per-endpoint config; `ipa_resource_src[]` / `ipa_resource_dst[]` encode hardware resource minima/maxima; `ipa_mem_local_data[]` lays out IPA-resident memory regions; `ipa_data_v3_1` is the exported descriptor.
- Dependencies/integration: Consumed by generic IPA core code through `struct ipa_data`; depends on shared enums/structs from `ipa_data.h`, `ipa_endpoint.h`, `ipa_mem.h`, and `ipa_version.h`.
- Risks/study notes: This is effectively board/silicon ABI data, not algorithmic code; correctness hinges on exact hardware values. Endpoint direction/resource-group assignments and memory offsets are especially important because higher layers assume they are authoritative.
