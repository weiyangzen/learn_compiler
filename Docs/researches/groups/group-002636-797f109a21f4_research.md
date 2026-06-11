## `sources/bpf-next/drivers/net/ethernet/sfc/ef10.c`
- Purpose: main EF10-family NIC implementation for Solarflare/Xilinx `sfc`, covering PF/VF probe/remove, MCDI transport, VI/PIO resource sizing, RX/TX/event queue setup, stats, resets, VLAN/filter plumbing, tunnel offloads, PTP, WoL stubs, self-test, and final `efx_nic_type` tables for Huntington/Medford/X4 variants.
- Important symbols/configuration: `efx_ef10_probe()` and `efx_ef10_remove()` own lifecycle; `efx_ef10_init_datapath_caps()` decodes firmware capabilities into `datapath_caps`, `datapath_caps2`, `piobuf_size`, DPCPU fw IDs, VI stride, and MAC stat count; `efx_ef10_dimension_resources()` allocates VIs and optional PIO buffers; `efx_ef10_tx_init()/tx_write()` and `efx_ef10_handle_rx_event()/ev_process()` implement datapath mechanics; `efx_ef10_get_stat_mask()` gates exposed counters by capabilities and port mode; `efx_hunt_a0_*_nic_type`/`efx_x4_nic_type` publish per-ASIC behavior.
- Dependencies: heavily coupled to MCDI helpers (`efx_mcdi_*`), common queue/ring logic (`tx_common.h`, `rx_common.h`, `net_driver.h`), firmware protocol constants (`mcdi_pcol.h`, `mcdi_functions.h`, `mcdi_filters.h`), SR-IOV/vswitch helpers, Linux netdev/ethtool/PTP/VLAN/UDP tunnel APIs, and MMIO register definitions from `ef10_regs.h`.
- Integration role: this is the EF10 hardware backend selected through `struct efx_nic_type`; upper layers use its callbacks for reset, IRQ, MAC/filter config, stats, RSS, MTD, SR-IOV, and tunnel registration while common code supplies channel, netdev, and MCDI orchestration.
- Risks: many behaviors are firmware-version/capability dependent, with multiple fallbacks and workarounds (`bug35388`, `61265`, `26807`); resource sizing can intentionally return `-EAGAIN` to trigger channel-count reduction; VLAN/tunnel/filter code relies on careful lock ordering; stats and PIO state must be reconstructed across MC reboot/reset; VF/PF split paths can diverge subtly.
- Study notes: read in slices: lifecycle/probe, resource sizing, queue setup, event handling, stats, then the `efx_nic_type` tables; treat `datapath_caps*` bits as the central switchboard for feature enablement; the reset/reboot paths are critical for understanding why many fields are marked “must_restore” or “must_check”.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100.c`
- Purpose: PCI-facing EF100 driver entrypoint. It discovers the function control window from Xilinx vendor capabilities, maps the correct BAR/offset, probes/removes the generic EF100 NIC layer, and registers the PCI driver.
- Important symbols/configuration: `struct ef100_func_ctl_window` stores discovered BAR/offset; `ef100_pci_find_func_ctrl_window()` scans `PCI_EXT_CAP_ID_VNDR` capabilities; `ef100_pci_walk_xilinx_table()` parses chained capability tables; `ef100_pci_probe()` selects defaults (`EFX_EF100_PCI_DEFAULT_BAR`) if no capability is present, initializes I/O, calls `type->probe`, then `ef100_probe_netdev()`.
- Dependencies: PCI config-space accessors, temporary BAR remapping via `efx_init_io()/efx_fini_io()`, Xilinx table formats from `ef100_regs.h`, EF100 netdev/NIC/SR-IOV helpers, and shared `efx_err_handlers`.
- Integration role: this file bridges raw PCI discovery to the higher-level EF100 NIC type objects (`ef100_pf_nic_type`, `ef100_vf_nic_type`), ensuring the rest of the driver sees a correctly mapped function control window regardless of vendor capability chaining.
- Risks: the capability parser is strict about lengths, revisions, BAR validity, and overflow bounds; continuation entries temporarily tear down and recreate BAR mappings, so failures in re-map/restore are disruptive; duplicated EF100 entries are treated as hard errors.
- Study notes: the parser is table-driven rather than fixed-BAR; understanding `ENTRY_FORMAT/ENTRY_SIZE/ENTRY_LAST` and VSEC `TBL_BAR/TBL_OFF_*` fields in `ef100_regs.h` is enough to follow probe behavior.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100.h`
- Purpose: minimal public header exporting the EF100 PCI driver object.
- Important symbols/configuration: `extern struct pci_driver ef100_pci_driver;`.
- Dependencies: implicitly consumed by module aggregation/registration code elsewhere.
- Integration role: gives other translation units a declaration for the PCI driver without exposing internals.
- Risks: none in this file; it is only a declaration surface.
- Study notes: this header exists to keep EF100 PCI registration decoupled from implementation details in `ef100.c`.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_ethtool.c`
- Purpose: EF100-specific ethtool ops wrapper, mostly reusing common `efx_ethtool_*` helpers and overriding ring-parameter reporting.
- Important symbols/configuration: `EFX_EF100_MAX_DMAQ_SIZE` fixes max RX/TX ring exposure to `16384`; `ef100_ethtool_get_ringparam()` reports current `efx->rxq_entries`/`txq_entries`; `ef100_ethtool_ops` wires in driver info, pause/FEC/RSS/stats/reset/module EEPROM hooks.
- Dependencies: common ethtool helpers, `mcdi_port_common.h`, `mcdi_functions.h`, and shared RSS context support.
- Integration role: assigned in `ef100_register_netdev()` so userspace tooling sees EF100 capabilities through standard ethtool entrypoints.
- Risks: the file itself is thin; correctness mostly depends on the shared helpers and on `EFX_EF100_MAX_DMAQ_SIZE` matching hardware/firmware limits.
- Study notes: useful mainly to see which common ethtool features EF100 exposes and that RSS context operations are enabled per-context (`rxfh_per_ctx_key = true`).

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_ethtool.h`
- Purpose: declaration header for EF100 ethtool operations.
- Important symbols/configuration: `extern const struct ethtool_ops ef100_ethtool_ops;`.
- Dependencies: consumed by EF100 netdev setup.
- Integration role: keeps `ef100_netdev.c` independent from ethtool implementation details.
- Risks: none beyond declaration drift if implementation signature changed elsewhere.
- Study notes: purely an interface header.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_netdev.c`
- Purpose: EF100 Linux netdevice lifecycle and ndo implementation. It opens/closes the datapath, allocates VIs/channels/interrupts, registers the netdev, and connects notifiers, devlink, SR-IOV, and TC representor support.
- Important symbols/configuration: `ef100_net_open()` performs ordered bring-up: interrupts, channels, VI allocation with retry-on-`-EAGAIN`, BAR remap, NAPI, filters, MAC stats, and carrier poll; `ef100_net_stop()` tears that state back down; `__ef100_hard_start_xmit()` selects a TX channel and calls `__ef100_enqueue_skb`; `ef100_netdev_ops` exposes ndo hooks; `ef100_probe_netdev()` allocates/configures `net_device`, enables feature flags, probes PHY/channels/filter table/MAC/devlink/notifiers, and optionally PF-only representor plumbing.
- Dependencies: common `efx` channel, TX/RX, filter, PHY, RSS, devlink, SR-IOV, and TC code; EF100 datapath capability parsing from `ef100_nic.c`; Linux notifier and rtnl APIs.
- Integration role: this is the OS-facing layer above `ef100_nic_type`; it translates generic hardware callbacks into a registered Ethernet interface and coordinates optional PF control-plane features like representors and MAE-driven TC.
- Risks: bring-up has many partial-failure points and compensates by calling `ef100_net_stop()`; VI allocation intentionally restarts with fewer channels, so observed queue topology can shrink; notifier/devlink locking must stay aligned with teardown paths to avoid leaks or stale registrations.
- Study notes: follow `ef100_probe_netdev()` first, then `ef100_net_open()/stop()`. The VI retry path and BAR remap are the most EF100-specific logic here.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_netdev.h`
- Purpose: public prototypes for EF100 netdev helpers and shared transmit entrypoint.
- Important symbols/configuration: declares `__ef100_hard_start_xmit()`, `ef100_netdev_event()`, `ef100_probe_netdev()`, and `ef100_remove_netdev()`.
- Dependencies: includes `linux/netdevice.h` and `ef100_rep.h` because representor TX can reuse the shared transmit path.
- Integration role: allows NIC/representor/SR-IOV code to invoke the netdev layer without circular implementation coupling.
- Risks: none in-file; main caution is that `__ef100_hard_start_xmit()` is a shared internal contract between PF netdev and representors.
- Study notes: use this header as the map of cross-file entrypoints into EF100 netdev code.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_nic.c`
- Purpose: core EF100 hardware backend. It implements MCDI transport, firmware capability parsing, design-parameter validation, event queue processing, stats, filter-table setup, reset policy, PHY probe, MAE/representor bootstrap, and the PF/VF `efx_nic_type` tables.
- Important symbols/configuration: `ef100_mcdi_*` functions define the EF100 MCDI mailbox transport; `efx_ef100_init_datapath_caps()` reads capability flags1/2/3 and enables TSOv3-related netdev features; `ef100_check_design_params()` parses the TLV parameter block exposed in MMIO and rejects incompatible hardware settings; `ef100_ev_process()` is phase-bit-driven unlike EF10’s “event present” model; `ef100_probe_main()` initializes defaults, checks firmware version (`>= 1.1.0.1000`), privilege mask, and unsupported unsolicited-event credits; `ef100_pf_nic_type`/`ef100_vf_nic_type` define the hardware contract.
- Dependencies: MMIO layout from `ef100_regs.h`, MCDI command helpers, common queue code, EF100 RX/TX helpers, MAE/TC/representor code, PHY helpers, and Linux reset/netdev APIs.
- Integration role: this is the central hardware abstraction below `ef100_netdev.c` and above low-level RX/TX helpers; it exposes all EF100-specific policy to the generic `efx` framework through `struct efx_nic_type`.
- Risks: design-parameter parsing is compatibility-critical and can fail probe on unknown required behavior; stats are refreshed through temporary atomic allocations; reset semantics are intentionally narrow (`RESET_TYPE_ALL` or disable), so management reset requests may leave the device closed; empty `ef100_mcdi_reboot_detected()` means reboot recovery is lighter than EF10’s and depends on higher layers reopening cleanly.
- Study notes: the TLV design-parameter parser is the most novel part; pair it with `ef100_regs.h` enum constants. Also note the deliberate firmware gate on old event descriptor formats and unsupported unsolicited-event credits.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_nic.h`
- Purpose: shared EF100 NIC declarations, stats enum, capability helper, and per-device private state.
- Important symbols/configuration: `struct ef100_nic_data` stores MCDI buffer, three capability words, warm boot count, event-queue phase bitmap, stats array, MAE/mport state, privilege flag `grp_mae`, and TSO design-parameter limits; `EF100_STAT_*` enumerates exposed hardware/software counters; `efx_ef100_has_cap()` tests capability bits using `MC_CMD_GET_CAPABILITIES_V4_OUT_*_LBN`.
- Dependencies: shared `net_driver.h`, `nic_common.h`, and MAC/client-handle helpers declared here but implemented in `ef100_nic.c`.
- Integration role: this header is the common contract for EF100 codepaths that need private NIC state or exported helpers.
- Risks: the capability macro is tied to V4 bit naming even though EF100 stores V2/V3 capability words separately; callers must pass the correct capability word explicitly.
- Study notes: `struct ef100_nic_data` is the compact summary of what EF100-specific runtime state exists across the driver.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_regs.h`
- Purpose: register map, descriptor layouts, event formats, vendor-capability table formats, and design-parameter constants for EF100/Riverhead hardware.
- Important symbols/configuration: BAR-discovery structures (`ESF_GZ_VSEC_*`, `ESF_GZ_CFGBAR_*`), MMIO register offsets (`ER_GZ_*`), RX/TX descriptor field definitions, event type enums (`ESE_GZ_EF100_EV_*`), RX prefix layout, design-parameter TLV enums/defaults (`ESE_EF100_DP_GZ_*`), and host-interface constants like `ESE_GZ_FCW_LEN` and `ESE_GZ_RX_PKT_PREFIX_LEN`.
- Dependencies: consumed throughout `ef100.c`, `ef100_nic.c`, and likely RX/TX-specific files not shown.
- Integration role: this file is the ABI surface between driver and EF100 hardware/firmware tables; parsing and MMIO logic elsewhere is almost entirely driven by these constants.
- Risks: many fields encode widths/shifts that must match hardware exactly; subtle misuse of byte-vs-bit shift constants would break capability parsing, queue doorbells, or descriptor construction.
- Study notes: prioritize these groups when reading with code: VSEC/CFGBAR definitions for PCI discovery, event/ring registers for queue processing, RX/TX descriptor formats for datapath, then design-parameter enums for probe-time compatibility checks.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rep.c`
- Purpose: EF100 VF representor implementation backed by MAE/mport switching. It creates representor netdevices, tracks pseudo-RX queues in software, forwards TX into the parent PF datapath, and integrates TC/devlink.
- Important symbols/configuration: `efx_ef100_rep_netdev_ops` provides ndo open/close/xmit/stats/TC hooks; `efx_ef100_rep_create_netdev()`/`efx_ef100_vfrep_create()` allocate and register representors; `efx_ef100_configure_rep()` resolves VF `mport` and installs a default MAE rule; `efx_ef100_rep_rx_packet()` queues received SKBs into a software ring limited by `rx_pring_size`; `efx_ef100_rep_poll()` drains that list via NAPI; helper predicates `ef100_mport_on_local_intf()` and `ef100_mport_is_vf()` classify mports.
- Dependencies: parent EF100 netdev transmit helper, MAE lookup/enumeration, TC rule management, devlink-port helpers, `rx_common.h`, and Linux NAPI/netdev APIs.
- Integration role: representors are a PF-only control/data-plane extension layered on top of MAE-capable EF100 devices, letting switchdev/flower offload steer VF traffic into separate netdevices.
- Risks: RX delivery uses copied SKBs and a software queue, so bursty traffic can trigger drops when `write_index - read_index > rx_pring_size`; list walks for `efx_ef100_find_rep_by_mport()` require caller-held `rcu_read_lock()` plus internal spinlock; representor TX stats count attempts, not successful hardware completion.
- Study notes: read with `ef100_probe_netdev_pf()` in mind. The representor RX path is intentionally simple: queue SKB copies, schedule NAPI, then inject via `netif_receive_skb_list()`.

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rep.h`
- Purpose: declarations and data structures for EF100 representor support.
- Important symbols/configuration: `struct efx_rep` stores parent PF, netdev, mport/VF index, pseudo-ring indices, default MAE rule, RX queue list/lock, NAPI object, software stats, and devlink port; exports create/destroy/find/init/fini helpers and the representor `net_device_ops`.
- Dependencies: shared `net_driver.h` and TC types from `tc.h`.
- Integration role: this header defines the cross-file contract used by EF100 netdev, MAE/TC, and RX code to manage representor instances.
- Risks: the comment on `efx_ef100_find_rep_by_mport()` explicitly warns that the caller must hold `rcu_read_lock()`; misuse would race against representor teardown.
- Study notes: `struct efx_rep` is the key object to understand representor lifecycle and the intentionally software-backed RX queue model.
