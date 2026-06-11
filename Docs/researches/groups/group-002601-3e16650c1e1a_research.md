## `sources/bpf-next/drivers/net/ethernet/natsemi/macsonic.c`
Purpose: Macintosh-specific wrapper around the shared SONIC core for onboard, Comm Slot, DuoDock, and NuBus SONIC Ethernet devices. It handles machine/card identification, register layout selection, MAC extraction, IRQ wiring, and driver registration for both `platform_driver` and `nubus_driver`.

Important symbols/configuration:
- `SONIC_READ/SONIC_WRITE` wrap NuBus register access using `lp->reg_offset`; correct `dev->base_addr` and `reg_offset` must be set before any register I/O.
- `enum macsonic_type` plus `macsonic_ident()` classify Apple/Dayna/DuoDock variants.
- `mac_onboard_sonic_probe()` and `mac_sonic_nubus_probe_board()` pick DMA width (`SONIC_BITMODE16/32`), register offset, DCR bits, IRQ, and perform reset/init sequencing.
- `mac_onboard_sonic_ethernet_addr()` prefers PROM, retries bit-reversed PROM bytes, then falls back to CAM entry 15, then random MAC.
- `macsonic_netdev_ops` delegates most runtime behavior to shared SONIC routines from `sonic.c`.

Dependencies:
- Heavy dependency on `sonic.h` ABI and the inlined `sonic.c` core.
- Uses classic Macintosh/NuBus platform APIs: `nubus_*`, `macintosh_config`, `via_alt_mapping`, `hwreg_present()`, `SLOT2IRQ()`.
- Uses Linux netdev/platform/nubus/DMA APIs.

Integration role:
- Thin board-support layer that converts machine-specific discovery and wiring into the generic SONIC descriptor/rx/tx logic.
- Registers both platform and NuBus probe paths, then hands off packet I/O to shared SONIC code.

Risks:
- Probe logic is heuristic and hardware-specific; wrong `reg_offset` or DMA width would corrupt register/DMA access.
- CAM fallback for MAC retrieval only works if firmware/MacOS already initialized the card.
- `module_init()` always returns `0` even if both platform and NuBus driver registration fail; failures are only remembered in `perr/nerr` for cleanup.
- Including `sonic.c` directly means the file is tightly coupled to SONIC core internals and compile-time macros.

Study notes:
- Read this together with `sonic.c`/`sonic.h`; this file mostly establishes environment and memory/register parameters.
- The PROM bit-reversal handling is a good clue that hardware data presentation differs across boards even when register layout mostly matches.

## `sources/bpf-next/drivers/net/ethernet/natsemi/natsemi.c`
Purpose: Full PCI Ethernet driver for NatSemi DP8381x devices, covering EEPROM/MDIO access, ring management, NAPI RX/TX paths, PHY/link management, WOL, ethtool, sysfs tuning, and suspend/resume.

Important symbols/configuration:
- Module params: `mtu`, `debug`, `rx_copybreak`, `dspcfg_workaround`, `options[]`, `full_duplex[]`.
- Ring sizes and timeouts: `TX_RING_SIZE`, `RX_RING_SIZE`, `TX_QUEUE_LEN`, `TX_TIMEOUT`, `NATSEMI_HW_TIMEOUT`.
- `struct netdev_private` holds DMA rings, SKB ownership, PHY/WOL state, DSP workaround state, NAPI/timer/locks.
- Register/bit enums define most hardware programming surface: `ChipCmd`, `ChipConfig`, `IntrStatus_bits`, `TxConfig_bits`, `RxConfig_bits`, `WolCmd_bits`, etc.
- Sysfs attribute `dspcfg_workaround` toggles the “possible random PHY reset” mitigation.
- `natsemi_probe1()` performs PCI enablement, nonstandard PM restoration, EEPROM MAC decode, PHY selection, feature setup, and `register_netdev()`.
- Data path centers on `alloc_ring()`, `init_ring()`, `start_tx()`, `intr_handler()`, `natsemi_poll()`, `netdev_rx()`, `netdev_tx_done()`.

Dependencies:
- PCI, NAPI, DMA mapping, MII/ethtool, rtnl, timers, and PM core.
- Internal/external PHY control depends on bit-banged MDIO over `EECtrl`.
- No split files here; this is a monolithic driver.

Integration role:
- Self-contained legacy PCI MAC/PHY driver with full Linux netdev lifecycle, management interfaces, and runtime recovery paths.
- Exposes ethtool, MII ioctls, sysfs, WOL, and PM hooks expected by core networking subsystems.

Risks:
- Big-endian support is explicitly called out as unfinished.
- Multiple hardware workarounds (`DSPCFG`, cable magic, internal/external PHY switching) imply fragile silicon/board behavior.
- RX reset/reinit paths and `hands_off` synchronization are subtle; bugs here would surface as storms, stuck RX/TX, or suspend races.
- `get_eeprom()` copies `eeprom->offset/len` from an internal buffer without validating bounds in the shown code; correctness depends on ethtool core validation.
- Direct `ioremap()` is used instead of managed helpers; cleanup paths must remain exact.

Study notes:
- The best reading order is: probe/setup, ring init, interrupt/NAPI flow, PHY/link management, then suspend/WOL.
- The comments are unusually valuable; they explain hardware quirks and intended synchronization model.

## `sources/bpf-next/drivers/net/ethernet/natsemi/ns83820.c`
Purpose: PCI gigabit Ethernet driver for DP83820-class devices, with custom RX/TX descriptor chains, tasklet-based RX processing, checksum/VLAN offload support, optical/copper link handling, and ethtool support.

Important symbols/configuration:
- Module params: `ihr`, `reset_phy`, `lnksts`.
- Descriptor format is abstracted via `DESC_*` offsets and `desc_addr_set()/desc_addr_get()` to handle 32-bit vs 64-bit DMA addresses.
- `struct rx_info` manages RX chain state separately from `struct ns83820`, which also carries TX indices, caches, locks, and timers.
- `ns83820_setup_rx()` initializes chained RX descriptors and enables interrupt sources; `ns83820_hard_start_xmit()` builds a linked TX descriptor chain, including skb frags.
- `phy_intr()` derives speed/duplex/link from `CFG`/TBI registers and reprograms MAC TX/RX duplex settings.
- `ns83820_do_isr()` is the main interrupt demux; RX work is deferred to `rx_tasklet`, TX completion is done inline.
- Probe path `ns83820_init_one()` configures DMA mask, allocates coherent rings, runs BIST/eeprom-load sequences, programs MAC features, then registers the netdev.

Dependencies:
- PCI + DMA mapping, tasklets, workqueues, timers, ethtool, optional VLAN acceleration (`CONFIG_VLAN_8021Q`).
- Uses many raw MMIO register sequences; no NAPI here.

Integration role:
- Standalone DP83820 driver with its own descriptor ABI and interrupt strategy, separate from `natsemi.c`.
- Bridges PCI hardware into standard netdev/ethtool operations and optional VLAN/checksum offloads.

Risks:
- RX path uses tasklets and manual interrupt masking rather than NAPI; latency and race behavior are more delicate than modern drivers.
- Several comments admit silicon/driver quirks, especially around link/autoneg, TX deadlocks, and jumbo limitations.
- `CFG_LNKSTS` polarity is module-configurable, indicating board-dependent semantics.
- Some code paths and PHY helpers are gated by `#if 0` / `PHY_CODE_IS_FINISHED`, so support is intentionally incomplete.
- Descriptor ownership and queue-stop logic are hand-rolled and depend on exact index arithmetic.

Study notes:
- Focus first on descriptor layout macros and ring ownership rules; most later logic assumes those semantics.
- The driver caches register values (`CFG_cache`, `IMR_cache`, `MEAR_cache`) heavily; understanding cache vs hardware truth matters.

## `sources/bpf-next/drivers/net/ethernet/natsemi/sonic.c`
Purpose: Shared SONIC Ethernet core implementation included by platform-specific frontends. It owns descriptor memory layout, open/close/init, TX/RX handling, multicast CAM programming, interrupt processing, and stats.

Important symbols/configuration:
- `sonic_msg_init()` initializes netif debug state from module param `sonic_debug`.
- `sonic_alloc_descriptors()` allocates one coherent block and slices it into CDA/TDA/RDA/RRA regions; layout must remain within one 64K boundary.
- `sonic_open()` allocates RX skbs, maps them for DMA, then calls `sonic_init()`.
- `sonic_init()` fully reprograms SONIC state: reset, resource area, RX descriptors, TX descriptors, CAM, RCR/TCR/IMR, RX enable.
- `sonic_send_packet()` appends a transmit descriptor, maps the skb, updates EOL ownership, and kicks TX.
- `sonic_interrupt()` handles RX, TX completion, error bits, counter overruns, and bus retry shutoff while holding `lp->lock`.
- `sonic_rx()` swaps used RX buffers with fresh allocations and advances RRA/RDA pointers.
- `sonic_multicast_list()` either enables promiscuous/all-multicast or loads up to 15 multicast addresses into the CAM, synchronizing against TX/CAM command overlap.

Dependencies:
- Requires `sonic.h` for register/descriptor definitions and platform-provided `SONIC_READ/SONIC_WRITE`.
- Expects `struct sonic_local` to be `netdev_priv()` and platform wrapper to fill `lp->device`, `dma_bitmode`, base register macros, and IRQ plumbing.

Integration role:
- Core reusable SONIC logic shared by Macintosh and Xtensa frontends via textual inclusion.
- Encapsulates most hardware behavior while leaving bus/register access and discovery to platform files.

Risks:
- Inclusion-based reuse means compile context defines behavior; wrong `SONIC_READ/WRITE` or `SONIC_RBSIZE` changes semantics globally for an includer.
- RX refill is per-packet replacement, so allocation failure directly becomes drop/reuse behavior.
- The lock must simultaneously protect shared ring state and reentrant interrupt handling for multi-IRQ macsonic.
- Some descriptor/address handling assumes 16-bit register fields assembled into 32-bit DMA addresses; mistakes here are catastrophic.

Study notes:
- Read with `sonic.h`; most magic numbers are descriptor-field offsets, not C struct members.
- The EOL-handling pattern for both RX and TX is central to understanding resource ownership.

## `sources/bpf-next/drivers/net/ethernet/natsemi/sonic.h`
Purpose: Hardware definition header for the SONIC core, covering registers, command/control bits, descriptor formats, queue sizing, per-device state, and inline helpers for bus-width/endian-sensitive DMA descriptor access.

Important symbols/configuration:
- Register offsets: `SONIC_CMD`, `SONIC_DCR`, `SONIC_RCR`, `SONIC_ISR`, `SONIC_SR`, etc.
- Bit definitions for command, DCR, RCR, TCR, interrupts, and defaults like `SONIC_IMR_DEFAULT`, `SONIC_RCR_DEFAULT`.
- Descriptor ABI constants: `SIZEOF_SONIC_RR/RD/TD/CD`, field offsets like `SONIC_RD_PKTPTR_L`, `SONIC_TD_LINK`.
- Queue sizing: `SONIC_NUM_RRS`, `SONIC_NUM_RDS`, `SONIC_NUM_TDS`, `SONIC_RBSIZE`, `SIZEOF_SONIC_DESC`.
- `struct sonic_local` stores descriptor pointers, DMA addresses, skb arrays, ring indices, stats, message level, and lock.
- Inline helpers `sonic_buf_put/get()` and the higher-level `sonic_*da_*` / `sonic_*ra_*` accessors encode bus-width and endian rules.

Dependencies:
- Assumes platform files define register MMIO macros and include this header before `sonic.c`.
- Uses Linux networking/DMA types through includers.

Integration role:
- Shared ABI contract between `sonic.c` and board wrappers such as `macsonic.c` and `xtsonic.c`.
- The lack of packed C descriptor structs is intentional; access is entirely macro/inlined offset based.

Risks:
- Header comments explicitly warn that many definitions are endian-dependent and historically required machine-specific fixes.
- `SONIC_BUS_SCALE()` changes descriptor spacing fundamentally; all address arithmetic depends on it.
- `SONIC_RBSIZE` is overridable by includers (`xtsonic.c` does this), so consumers must notice compile-time specialization.

Study notes:
- Treat this as the SONIC hardware ABI reference for the subset.
- The `struct sonic_local` fields line up directly with the lifecycle in `sonic.c`; reading both together is necessary.

## `sources/bpf-next/drivers/net/ethernet/natsemi/xtsonic.c`
Purpose: Xtensa XT2000 platform wrapper for the shared SONIC core. It probes a fixed onboard SONIC, validates revision, extracts MAC, allocates descriptor memory, wires IRQ/memory resources, and registers a `platform_driver`.

Important symbols/configuration:
- Overrides `SONIC_RBSIZE` from 1520 to 1524 because Xtensa 32-bit EOBC semantics differ from the generic header comment.
- `SONIC_READ/SONIC_WRITE` directly dereference `dev->base_addr` as 32-bit register space.
- `known_revisions[]` uses silicon revision matching instead of MAC prefix heuristics.
- `sonic_probe1()` reserves MMIO region, resets/programs the chip enough to read CAM MAC, sets `lp->dma_bitmode = SONIC_BITMODE32`, allocates descriptors, and initializes netdev ops/watchdog.
- `xtsonic_open()/xtsonic_close()` just request/free IRQ around `sonic_open()/sonic_close()`.

Dependencies:
- Includes `sonic.h` and inlines `sonic.c`.
- Uses platform resource APIs plus Xtensa/arch helpers and external board NVRAM helpers declared but not used in the shown code.

Integration role:
- Minimal platform shim adapting XT2000 fixed hardware to generic SONIC core behavior.
- Owns resource reservation/release and platform-driver lifecycle.

Risks:
- Hardcoded MMIO access model assumes 32-bit register space and exact Xtensa board mapping.
- Probe reads MAC from CAM after reset, assuming loader/firmware initialized it.
- Overriding `SONIC_RBSIZE` changes core behavior for this translation unit only; that split is easy to miss when comparing against `sonic.c` and `sonic.h`.

Study notes:
- Compare with `macsonic.c` to see how the same SONIC core is reused across very different bus/platform arrangements.
- The local `SONIC_RBSIZE` override is the main platform-specific gotcha.

## `sources/bpf-next/drivers/net/ethernet/netronome/Kconfig`
Purpose: Kconfig entrypoint for Netronome Ethernet drivers and feature toggles.

Important symbols/configuration:
- `NET_VENDOR_NETRONOME` gates vendor submenu visibility only.
- `NFP` is the main tristate for NFP4000/NFP6000 NIC support; depends on `PCI_MSI`, VXLAN availability, and TLS/TLS_DEVICE.
- `NFP_APP_FLOWER`, `NFP_APP_ABM_NIC`, `NFP_NET_IPSEC`, and `NFP_DEBUG` are feature toggles layered on top of `NFP`.
- `NFP` selects `NET_DEVLINK`, `CRC32`, and `DIMLIB`.

Dependencies:
- Build-time integration with PCI MSI, switchdev, XFRM offload, devlink, TLS device offload, and VXLAN.

Integration role:
- Controls which Netronome subsystems are compiled into `nfp.ko`, including TC flower, ABM NIC, and IPsec offload.

Risks:
- Several features note firmware requirements; build enablement does not imply runtime support.
- TLS dependency is strict enough that `NFP` itself is gated on TLS/TLS_DEVICE config presence.

Study notes:
- This file explains why ABM code is conditionally linked later in `nfp/Makefile`.
- `default y` on several feature booleans means many subsystems are compiled unless explicitly disabled.

## `sources/bpf-next/drivers/net/ethernet/netronome/Makefile`
Purpose: Top-level build glue for Netronome Ethernet drivers.

Important symbols/configuration:
- `obj-$(CONFIG_NFP) += nfp/` delegates all implementation to the `nfp` subdirectory when `CONFIG_NFP` is enabled.

Dependencies:
- Purely Kbuild integration; depends on `CONFIG_NFP`.

Integration role:
- Minimal aggregator connecting vendor-level directory to the actual `nfp` composite driver.

Risks:
- None in logic; it just forwards build control.

Study notes:
- Real composition happens in `netronome/nfp/Makefile`.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/Makefile`
Purpose: Kbuild composition file for `nfp.ko`, listing core objects and conditionally included feature modules.

Important symbols/configuration:
- `nfp-objs` aggregates core CPP/NSP infrastructure, datapath variants (`nfd3`, `nfdk`), common netdev pieces, representor/SR-IOV support, and NIC app code.
- Conditional additions:
  - `CONFIG_TLS_DEVICE` adds `crypto/tls.o`.
  - `CONFIG_NFP_APP_FLOWER` adds TC flower offload objects.
  - `CONFIG_BPF_SYSCALL` adds BPF offload/JIT objects.
  - `CONFIG_NFP_APP_ABM_NIC` adds `abm/*.o`.
  - `CONFIG_NFP_NET_IPSEC`, `CONFIG_NFP_DEBUG`, `CONFIG_DCB` add optional crypto/debug/DCB objects.

Dependencies:
- Mirrors the feature flags from Kconfig and internal directory layout.

Integration role:
- Defines the link-time shape of the monolithic `nfp` driver, making ABM and other apps plug into one module.

Risks:
- Inclusion order matters for symbol resolution only indirectly, but object list documents subsystem boundaries.
- ABM support is not a separate module; it is linked into `nfp.ko` when enabled.

Study notes:
- Useful map for navigating the large NFP tree: core (`nfpcore`), datapaths (`nfd3`, `nfdk`), apps (`flower`, `bpf`, `abm`, `nic`), and common netdev code.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/cls.c`
Purpose: ABM traffic-control classifier offload for `u32` filters, translating DSCP-based `tc u32` matches into firmware queue-band priority maps.

Important symbols/configuration:
- `struct nfp_abm_u32_match` stores offloaded rule handle, target band, and condensed 8-bit DSCP mask/value.
- `nfp_abm_u32_check_knode()` aggressively validates that only a very small `u32` subset is allowed:
  - no actions
  - no linked nodes
  - exactly one key
  - no variable offsets/hashing/mark matches
  - only IPv4/IPv6 DSCP field matching
  - classid must fit available bands.
- `nfp_abm_update_band_map()` packs band selections into `alink->prio_map` according to firmware bit width and `abm->num_prios/num_bands`.
- `nfp_abm_u32_knode_replace()` rejects conflicting mappings and updates or inserts an offloaded match.
- `nfp_abm_setup_tc_block_cb()` hooks into `TC_SETUP_BLOCK` handling and only accepts `TC_SETUP_CLSU32`.

Dependencies:
- TC classifier/UAPI structures (`tc_cls_u32_knode`, `flow_block_offload`), `nfp_abm_link`, firmware programming via `nfp_abm_ctrl_prio_map_update()`.
- Uses `extack` messaging heavily for user-visible rejection reasons.

Integration role:
- Policy translation layer between Linux TC u32 classifier semantics and the ABM firmware’s DSCP-to-band map model.
- Updates qdisc offload state indirectly through `nfp_abm_update_band_map()`.

Risks:
- Supported classifier subset is intentionally narrow; unsupported constructs fail with `-EOPNOTSUPP`.
- Conflict detection is mask/value based and assumes overlapping DSCP spaces with different bands are invalid.
- `err_delete` path deletes existing offload state on replace failure, so failed updates can remove prior mappings for the same handle.

Study notes:
- This is not generic TC offload; it is specifically DSCP-class-selector to queue-band mapping.
- Read alongside `ctrl.c` to see how the packed `prio_map` reaches firmware.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/ctrl.c`
Purpose: Firmware/runtime control layer for ABM features: symbol discovery, queue threshold/action programming, queue/RED stats reads, and DSCP priority map mailbox updates.

Important symbols/configuration:
- Symbol name templates like `NFP_NUM_PRIOS_SYM_NAME`, `NFP_QLVL_SYM_NAME`, `NFP_QMSTAT_SYM_NAME` encode how firmware exposes per-PF ABM state through runtime symbols.
- `nfp_abm_ctrl_stat()` is the shared helper for reading queue/band stats from runtime symbols.
- `__nfp_abm_ctrl_set_q_lvl()` / `__nfp_abm_ctrl_set_q_act()` cache programmed thresholds/actions and skip redundant writes.
- `nfp_abm_ctrl_prio_map_update()` uses the `nfp_net` mailbox TLV space to push DSCP->band mappings to firmware.
- `nfp_abm_ctrl_find_addrs()` discovers firmware capabilities: RED support, number of bands/prios, action mask, runtime symbol addresses, and derived `prio_map_len` / `dscp_mask`.

Dependencies:
- NFP runtime symbol table (`nfp_rtsym_*`), mailbox helpers (`nfp_mbox_cmd`, `nfp_net_mbox_*`), NFP net config space, and ABM link/app structures.

Integration role:
- Acts as the ABM hardware abstraction boundary. Higher ABM code calls into this file instead of touching firmware symbol names or mailbox layout directly.

Risks:
- Runtime depends on exact firmware symbol names and sizes; mismatches are fatal and reported via `nfp_err()`.
- `num_bands` and `num_prios` must be powers of two and mutually sane; otherwise initialization aborts.
- Stats paths silently return `0` after logged failures in some aggregation helpers.
- Mailbox size validation is deferred to `nfp_abm_ctrl_prio_check_params()` per-link.

Study notes:
- This file reveals the real firmware contract: runtime symbols for counters/thresholds plus mailbox-based prio-map reconfiguration.
- The distinction between “prio aware” and simple mode (`nfp_abm_has_prio()`) affects both stats source and mailbox requirements.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/main.c`
Purpose: Main ABM app integration for the NFP driver. It manages app initialization/cleanup, per-vNIC ABM link state, representor creation, eswitch mode transitions, qdisc/TC setup dispatch, persistent MAC assignment, and app registration.

Important symbols/configuration:
- `nfp_abm_setup_tc()` routes TC requests to ABM root qdisc, MQ, RED/GRED, or classifier-block handlers, but only for PF-port representors.
- `nfp_abm_spawn_repr()` creates PF and physical-port representors, initializes `nfp_port`, and binds `alink` as `repr->app_priv`.
- `nfp_abm_eswitch_mode_set()` flips between `DEVLINK_ESWITCH_MODE_LEGACY` and `SWITCHDEV`; switchdev enables queue management in firmware and spawns representors.
- `nfp_abm_vnic_alloc()` creates `struct nfp_abm_link`, reads firmware params, allocates `prio_map`, marks the port configured, assigns persistent/random MAC, and sets up qdisc tracking.
- `nfp_abm_fw_init_reset()` seeds all thresholds to `NFP_ABM_LVL_INFINITY`, actions to drop, and disables queue management.
- `app_abm` exports the ABM app hooks to the broader NFP app framework.

Dependencies:
- Core NFP app/pf/vnic/representor/port infrastructure.
- ABM control helpers from `ctrl.c`, classifier/qdisc helpers from other ABM files, NSP hwinfo lookup for persistent MACs.

Integration role:
- Top-level lifecycle and policy coordinator for the ABM feature set inside the larger `nfp` driver.
- Bridges devlink eswitch mode, representors, firmware ABM capability detection, and per-vNIC qdisc state.

Risks:
- Switchdev enablement is conditional on firmware RED support; otherwise `-EOPNOTSUPP`.
- Representor creation failure during switchdev transition requires cleanup of already-created representors and queue management state.
- Persistent MAC lookup is best-effort and falls back to random MAC in several failure cases.
- The code assumes ETH table count matches `max_data_vnics`; mismatch aborts app init.

Study notes:
- This file is the control-plane entrypoint; it is best read after `ctrl.c` and `cls.c`.
- The ABM app is tightly bound to the NFP app framework rather than being a standalone network driver.
