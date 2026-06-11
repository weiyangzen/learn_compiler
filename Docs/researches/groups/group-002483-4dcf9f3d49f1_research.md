## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/phy.c`
- Purpose: main PHY control/diagnostic implementation for `e1000e`; it handles MDIO register access, per-PHY-family setup, autonegotiation, forced speed/duplex, cable diagnostics, polarity checks, power state transitions, resets, and special page/addressing schemes for BM/HV-era PHYs.
- Important symbols: low-level accessors `e1000e_read_phy_reg_mdic`/`e1000e_write_phy_reg_mdic`; family wrappers for M88/IGP/BM/HV/Kumeran; setup paths such as `e1000e_copper_link_setup_m88`, `_igp`, `_82577`; link orchestration `e1000e_setup_copper_link`; diagnostics `e1000e_get_phy_info_*`, `e1000e_get_cable_length_*`, `e1000e_check_downshift`; reset/power functions `e1000e_phy_hw_reset_generic`, `e1000e_phy_sw_reset`, `e1000_power_{up,down}_phy_copper`.
- Dependencies: relies heavily on `struct e1000_hw`/`hw->phy.ops` callbacks, `e1e_rphy`/`e1e_wphy`, CSR access macros like `er32`/`ew32`, register/bit definitions from headers, Linux sleep/delay helpers, and ethtool-visible PHY state fields in `struct e1000_phy_info`.
- Integration role: this is the PHY-side state machine behind link bring-up and maintenance; higher driver layers select an ops table per MAC/PHY type and then use these routines to abstract large hardware differences across Intel copper PHY generations.
- Hardware-modeling detail: BM/HV accesses encode page+register into synthetic offsets and then decode them with helpers like `BM_PHY_REG_PAGE`, `BM_PHY_REG_NUM`; wakeup page `800` and HV debug pages use nonstandard address/data opcodes or debug ports rather than plain paged MDIO.
- Risks: many paths depend on exact delay timing, sticky status semantics, page/address side effects on `hw->phy.addr`, and optional semaphore ownership (`locked`/`page_set` variants). A missed restore/release or wrong page selection would corrupt later MDIO accesses.
- Another risk area: several init/reset scripts ignore intermediate return values (`e1000e_phy_init_script_igp3` writes many magic constants without checking each result), which matches low-level bring-up style but makes partial-failure diagnosis hard.
- Study notes: track the call layering from generic MDIC access up through family wrappers, then compare autoneg vs forced-speed flows. The BM/HV wakeup/debug access helpers are the most specialized logic in the file.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/phy.h`
- Purpose: public PHY header for `e1000e`; exposes PHY helper prototypes and defines the register map/bitfields used by `phy.c` and sibling driver files.
- Important symbols: API surface for PHY setup/reset/read/write/info functions; page encoding helpers `BM_PHY_REG`, `BM_PHY_REG_PAGE`, `BM_PHY_REG_NUM`; family-specific register constants for IGP/BM/HV/IFE/82577; `E1000_MAX_PHY_ADDR` and cable-length-related constants.
- Dependencies: requires `struct e1000_hw`, `enum e1000_phy_type`, `MAX_PHY_REG_ADDRESS`, `PHY_PAGE_SHIFT`, `BIT()`, and related core type definitions from broader `e1000e` headers.
- Integration role: acts as the contract layer between PHY implementation and the rest of the driver; it also centralizes the magic register numbers needed for per-generation PHY handling.
- Risks: synthetic register encoding macros are easy to misuse because they mix page bits and upper register bits into one offset; any mismatch between encoding and decoding logic would silently access wrong PHY registers.
- Study notes: useful to read alongside `phy.c`; many control paths in `phy.c` become much clearer once the page-selection, wakeup-page, and 82577/HV register defines are visible here.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/ptp.c`
- Purpose: Precision Time Protocol support for `e1000e`, implementing the PHC callbacks, timecounter management, optional ART cross-timestamping, and periodic overflow maintenance.
- Important symbols: PHC ops `e1000e_phc_adjfine`, `e1000e_phc_adjtime`, `e1000e_phc_gettimex`, `e1000e_phc_settime`, `e1000e_phc_enable`; optional `e1000e_phc_get_syncdevicetime`/`e1000e_phc_getcrosststamp`; lifecycle hooks `e1000e_ptp_init` and `e1000e_ptp_remove`.
- Dependencies: Linux PTP/timekeeping APIs (`ptp_clock_info`, `timecounter`, `cyclecounter`, `get_device_system_crosststamp`), hardware timestamp registers (`TIMINCA`, `SYSSTMPL/H`, `PLTSTMPL/H`, `TSYNCTXCTL`, `TSYNCRXCTL`), and adapter serialization via `adapter->systim_lock`.
- Integration role: bridges NIC timestamp hardware into the kernel PHC subsystem; `e1000e_ptp_init` publishes the clock only for adapters marked with `FLAG_HAS_HW_TIMESTAMP` and tunes `max_adj` by MAC generation and clock source mode.
- Risks: comments explicitly note non-monotonic raw `SYSTIM` reads; correctness depends on wrapping all timecounter touches with `systim_lock`. Cross-timestamp support is conditional on both hardware generation and `X86_FEATURE_ART`.
- Another risk: the sync-device-time path polls `TSYNCTXCTL_SYNC_COMP` only a few times (`MAX_HW_WAIT_COUNT == 3`), so failures surface quickly as `-ETIMEDOUT`.
- Study notes: the core model is “hardware cycle counter + kernel timecounter translation”; focus on how `TIMINCA` frequency adjustment and `timecounter_*` helpers separate raw hardware units from nanosecond time.

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/regs.h`
- Purpose: central CSR register-offset header for `e1000e`, including general MAC registers, queue register families, stats registers, timestamping registers, and a few PHY-related CSR aliases.
- Important symbols: base control/status registers (`E1000_CTRL`, `E1000_STATUS`, `E1000_MDIC`, `E1000_MANC`), queue macros (`E1000_RDBAL`, `E1000_TDBAL`, etc.), PTP registers (`E1000_SYSTIML/H`, `E1000_TIMINCA`, `E1000_SYSSTMP*`, `E1000_PLTSTMP*`), and `E1000_KMRNCTRLSTA`.
- Dependencies: consumed by low-level access macros and by functional modules such as PHY, Tx/Rx queue management, stats, and PTP code.
- Integration role: provides the numeric ABI between driver code and device MMIO layout; macroized queue register addressing hides layout differences between early and later queue indices.
- Risks: many offsets are reused under different feature names (`E1000_FEXT` and `E1000_FCAH`, etc.); correctness depends on using the name that matches the active hardware function, not just the raw address.
- Study notes: for this subset, the most immediately relevant constants are `E1000_MDIC`, `E1000_MANC`, `E1000_KMRNCTRLSTA`, `E1000_PHY_CTRL`, and the PTP register block.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/Makefile`
- Purpose: Kbuild manifest for the Intel `fm10k` Ethernet Switch Host Interface driver.
- Important symbols/configuration: always builds core objects into `fm10k.o`; conditionally adds `fm10k_debugfs.o` under `CONFIG_DEBUG_FS` and `fm10k_dcbnl.o` under `CONFIG_DCB`.
- Dependencies: gated by `CONFIG_FM10K`; compilation unit composition reflects PF/VF support (`fm10k_pf.o`, `fm10k_vf.o`), mailbox logic, IOV, ethtool, and optional debug/DCB support.
- Integration role: defines the driver’s final object graph and feature toggles at build time.
- Risks: feature-specific code must compile cleanly when omitted; any header/API assumptions in `debugfs` or `dcbnl` code need proper `#ifdef` insulation, which is visible elsewhere in the subset.
- Study notes: this file is a compact roadmap of major fm10k subsystems.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k.h`
- Purpose: top-level private driver header for `fm10k`; defines core runtime structures, queue/ring layout, flags/state machines, statistics containers, and subsystem function prototypes.
- Important symbols: `struct fm10k_ring`, `struct fm10k_q_vector`, `struct fm10k_intfc`, `struct fm10k_iov_data`, `struct fm10k_macvlan_request`; queue/ring constants such as descriptor limits and ITR defaults; state bits in `enum fm10k_flags_t` and `enum fm10k_state_t`.
- Dependencies: Linux networking/pci headers plus device-specific PF/VF headers. Many types referenced here (`fm10k_hw`, descriptors, mailbox/state helpers) come from other fm10k headers not shown.
- Integration role: this is the shared internal contract across almost every fm10k `.c` file; most driver subsystems hang off `struct fm10k_intfc`, which aggregates queueing, stats, IRQ vectors, SR-IOV, RSS state, deferred work, and locks.
- Notable design points: Tx and Rx rings share one struct with unions for buffer types and stats; q_vectors use flexible-array storage for colocated ring objects; ring features (`RSS`, `QOS`) abstract queue-to-feature mapping.
- Risks: many concurrent subsystems update `fm10k_intfc` using bitmaps, timers, workqueues, RCU, and spinlocks; misuse of state bits or lock ordering would be a primary correctness hazard.
- Study notes: understand `fm10k_intfc` first, then trace how individual modules populate or consume fields such as `ring_feature`, `iov_data`, `rx_pause`, `reta`, `rssrk`, and the service/macvlan work items.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_common.c`
- Purpose: generic low-level fm10k hardware helpers for PCIe capability discovery, queue shutdown, stats accumulation, invariant initialization, and host-state detection.
- Important symbols: `fm10k_get_bus_info_generic`, `fm10k_get_invariants_generic`, `fm10k_start_hw_generic`, `fm10k_disable_queues_generic`, `fm10k_stop_hw_generic`, `fm10k_update_hw_stats_q`, `fm10k_get_host_state_generic`.
- Dependencies: PCI config readers (`fm10k_read_pci_cfg_word`), MMIO accessors, register constants such as `FM10K_TXDCTL`, `FM10K_RXQCTL`, queue stats registers, mailbox ops, and hardware struct subobjects like `hw->mac`, `hw->mbx`, and stats records.
- Integration role: provides reusable implementations likely installed into hardware-op tables for both PF and VF variants where behavior is common.
- Stats model: reads 32-bit and 48-bit counters as deltas relative to software-maintained bases, then conditionally accumulates into queue-visible counts only if queue ownership IDs stayed stable during sampling.
- Risks: queue-disable and stats-update loops are race-sensitive around live hardware ownership changes; the code mitigates this with repeated owner-ID reads and timeout-based polling, but stale/removed devices remain a special case handled via `FM10K_REMOVED`.
- Another risk: `fm10k_get_host_state_generic` treats mailbox timeout, lost Tx-enable, and missing logical-port map as link-readiness faults, so it couples control-plane health directly to reported host readiness.
- Study notes: the queue stats update logic is a good example of defensive sampling against reassignable hardware queues.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_common.h`
- Purpose: header for fm10k generic hardware helpers and raw register access macros.
- Important symbols: `FM10K_REMOVED`, `fm10k_write_reg`, `fm10k_write_sw_reg`, `fm10k_write_flush`, plus prototypes for generic bus/invariant/queue/stats/host-state helpers.
- Dependencies: `fm10k_type.h` for hardware structs and register constants; Linux MMIO helpers such as `writel`; `READ_ONCE` and `unlikely`.
- Integration role: standardizes safe MMIO access patterns across the fm10k driver, especially around hot-unplug or device-removal cases where `hw_addr`/`sw_addr` may be null.
- Risks: accessors silently no-op when the mapped address is gone; that is correct for teardown safety but can mask higher-level logic errors if callers assume writes always hit hardware.
- Study notes: this file is small but central; its MMIO macros explain the removal-aware behavior seen across `fm10k_common.c` and `fm10k_ethtool.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_dcbnl.c`
- Purpose: Data Center Bridging netlink integration for fm10k, limited to IEEE ETS/PFC-style configuration.
- Important symbols: `fm10k_dcbnl_ieee_getets`/`setets`, `fm10k_dcbnl_ieee_getpfc`/`setpfc`, `fm10k_dcbnl_getdcbx`, `fm10k_dcbnl_setdcbx`, and installer `fm10k_dcbnl_set_ops`.
- Dependencies: DCBNL kernel APIs, `netdev_get_num_tc`, priority/TC map helpers, `fm10k_setup_tc`, `fm10k_update_rx_drop_en`, and `struct fm10k_intfc::pfc_en`.
- Integration role: exposes a constrained DCB surface: strict-priority ETS only, host-managed IEEE DCBX only, and PFC state stored in the interface struct then pushed into queue drop-enable behavior when running.
- Risks: unsupported configurations fail fast with `-EINVAL`; there is no traffic shaping or CBS support, so user space expecting richer DCB behavior must be handled by policy above this layer.
- Study notes: this module is intentionally narrow; it mainly translates between standard DCBNL structs and the driver’s limited TC/PFC controls.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_debugfs.c`
- Purpose: debugfs support for dumping Tx/Rx descriptor rings per q_vector.
- Important symbols: seqfile callbacks for descriptor iteration, `fm10k_dbg_q_vector_init`/`exit`, `fm10k_dbg_intfc_init`/`exit`, `fm10k_dbg_init`/`exit`.
- Dependencies: `debugfs`, `seq_file`, ring descriptor layout macros `FM10K_TX_DESC`/`FM10K_RX_DESC`, and q_vector/ring ownership fields from `fm10k.h`.
- Integration role: creates a driver root directory, per-interface subdirectories named by PCI device, then per-q_vector directories containing one file per Tx/Rx ring that prints raw descriptor contents.
- Risks: purely diagnostic, but it exposes low-level live ring state; output correctness assumes descriptor memory is valid and not concurrently freed. The code handles unallocated rings by printing a message instead of dereferencing `NULL`.
- Study notes: useful for understanding on-wire descriptor formats and queue ownership; the show functions reveal which fields the driver considers most important for manual inspection.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_ethtool.c`
- Purpose: fm10k ethtool implementation covering stats, register dumps, ring sizing, interrupt moderation, RSS configuration, self-tests, channels, pause settings, and driver info.
- Important symbols: string/stat descriptor tables (`struct fm10k_stats` and `fm10k_gstrings_*` arrays); stats readers `fm10k_get_ethtool_stats`; register dump helpers `fm10k_get_reg_q`, `fm10k_get_reg_vsi`, `fm10k_get_regs`; mutable controls such as `fm10k_set_ringparam`, `fm10k_set_coalesce`, `fm10k_set_rssh_fields`, `fm10k_set_rssh`, `fm10k_set_channels`; installer `fm10k_set_ethtool_ops`.
- Dependencies: ethtool APIs, fm10k MMIO helpers, queue/resource setup/teardown routines, mailbox test helpers, RSS constants/registers, and interface state bits for reset serialization.
- Integration role: this is the main operational tuning/inspection surface for administrators; it both reports software/hardware state and directly reconfigures queueing, RSS hash policy, RETA keys, ring sizes, and interrupt coalescing.
- Risks: `fm10k_set_ringparam` performs live resource replacement under the `__FM10K_RESETTING` bit, temporarily bringing the device down; failures are handled carefully, but it is one of the most stateful mutation paths in the subset.
- Another risk: enabling UDP RSS via `fm10k_set_rssh_fields` deliberately warns about fragmented packet reordering; this is a user-visible behavior tradeoff, not just a tuning knob.
- Study notes: the stats-string abstraction is worth noting because the same metadata drives both string export and typed value extraction. The register dump layout also documents major PF/VF hardware blocks.

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_iov.c`
- Purpose: SR-IOV PF-side orchestration for fm10k, including VF mailbox handling, VF reset/resource lifecycle, SR-IOV enable/disable, VF MAC/VLAN/bandwidth ndo operations, and VF stats aggregation.
- Important symbols: mailbox handlers `fm10k_iov_msg_queue_mac_vlan`, `fm10k_iov_msg_error`, dispatch table `iov_mbx_data`; event processors `fm10k_iov_event` and `fm10k_iov_mbx`; lifecycle helpers `fm10k_iov_suspend`, `fm10k_iov_resume`, `fm10k_iov_alloc_data`, `fm10k_iov_free_data`, `fm10k_iov_configure`, `fm10k_iov_disable`; ndo entry points `fm10k_ndo_set_vf_mac`, `_set_vf_vlan`, `_set_vf_bw`, `_get_vf_config`, `_get_vf_stats`.
- Dependencies: PF/VF headers, mailbox/TLV helpers, PCI SR-IOV APIs, RCU, interface mailbox/macvlan queues, MAC ops for VLAN/LPORT/DGLORT configuration, and VF info state fields such as `pf_vid`, `sw_vid`, `vf_flags`, `glort`, `rate`.
- Integration role: implements the PF control plane for virtual functions. It validates VF requests, rate-limits mailbox pressure via queued MAC/VLAN updates, assigns hardware resources on resume, and translates admin ndo calls into VF reconfiguration.
- Concurrency model: `iov_data` is RCU-protected; per-interface mailbox operations use `mbx_lock`; some paths intentionally process switch-manager mailbox traffic first to avoid starvation and hardware mailbox exhaustion.
- Risks: mailbox-driven MAC/VLAN handling mixes guest requests, PF administrative policy, and switch-manager backpressure. Bugs here could leak VLAN reachability, mis-handle locked MACs, or starve specific VFs; the `next_vf_mbx` round-robin pointer is the fairness mechanism.
- Another notable risk: `fm10k_mask_aer_comp_abort` intentionally downgrades PCIe error reporting because mis-owned VF queue reads can trigger completer aborts; that is a hardware/virtualization containment workaround with platform-level implications.
- Study notes: start with `fm10k_iov_configure`/`resume` for resource setup, then follow VF request flow through `fm10k_iov_mbx` into `fm10k_iov_msg_queue_mac_vlan`. The distinction between `pf_vid` and `sw_vid` is important for understanding VLAN policy.
