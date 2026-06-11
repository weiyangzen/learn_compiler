## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ethtool.c`
Purpose: shared `ethtool` implementation for Wangxun devices. It exposes statistics, link/WoL/pause/ring/coalesce/channel/RSS/timestamp operations, plus a reduced VF-only `ethtool_ops`.

Important symbols/configuration:
- `struct wx_stats`, `WX_STAT`, and the `wx_gstrings_*` tables define how driver fields in `struct wx` are exported as ethtool stats.
- `wx_get_sset_count`, `wx_get_strings`, `wx_get_ethtool_stats` build the stats ABI dynamically based on `WX_FLAG_FDIR_CAPABLE` and `WX_FLAG_RSC_CAPABLE`.
- `wx_set_coalesce` applies device-type-specific ITR limits (`WX_SP_MAX_EITR`, `WX_AML_MAX_EITR`, `WX_EM_MAX_EITR`) and toggles adaptive moderation and RSC.
- `wx_get/set_rxfh`, `wx_get/set_rxfh_fields` expose RSS indirection/key/hash-field configuration, backed by `wx_store_reta`, `wx_store_rsskey`, and `wx_config_rss_field`.
- `wx_get_ts_info` and `wx_get_ptp_stats` surface PTP timestamping capabilities and counters.

Dependencies:
- Uses shared hardware/library entry points from `wx_hw.c` and `wx_lib.c`: `wx_update_stats`, `wx_write_eitr`, `wx_rss_indir_tbl_entries`, `wx_store_reta`, `wx_store_rsskey`, `wx_config_rss_field`.
- Relies heavily on kernel phylink helpers (`phylink_ethtool_*`) and ethtool helper formatting APIs.
- Reads and mutates feature/behavior flags in `wx->flags`, queue/vector arrays, and PTP state in `struct wx`.

Integration role:
- This is the user-visible control/observability layer for the shared driver core.
- It translates internal queue/RSS/RSC/PTP state into standardized ethtool interfaces, including VF-specific ops setup via `wx_set_ethtool_ops_vf`.

Risks:
- `WX_NUM_RX_QUEUES` is aliased to `netdev->num_tx_queues`; comments admit this is a workaround, so stats/reporting assume symmetric queue allocation.
- `wx_get_drvinfo` adds Flow Director stats to `n_stats` but not RSC stats, while other stat paths include both; this looks like a possible count mismatch risk.
- `wx_set_channels` insists `other_count == 1`; callers expecting zero/non-MSI-X behavior may hit `-EINVAL`.
- RSS setters do not validate indirection entries against queue count here; correctness depends on lower layers and caller behavior.

Study notes:
- Good file to trace management-plane behavior: almost every runtime-tunable datapath feature has an ethtool entry here.
- The VF `ethtool_ops` are intentionally minimal and omit setters/state-changing operations.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ethtool.h`
Purpose: public prototypes for the shared ethtool helpers used by PF/VF drivers in this library.

Important symbols/configuration:
- Declares all exported hooks from `wx_ethtool.c`, including stats, link settings, WoL, pause, ring/coalesce, RSS, message level, timestamp info, PTP stats, and VF ops setup.
- Function signatures match modern ethtool kernel interfaces (`kernel_ethtool_ringparam`, `kernel_ethtool_coalesce`, `ethtool_rxfh_param`, `ethtool_rxfh_fields`).

Dependencies:
- Depends on kernel netdevice/ethtool types and the shared `struct wx`-based implementation, though the struct itself is opaque here.

Integration role:
- Serves as the API boundary for board-specific drivers to reuse the common ethtool implementation.

Risks:
- Header is prototype-only; behavioral coupling is implicit. Consumers must match the feature/flag expectations of `wx_ethtool.c`.

Study notes:
- Useful index for which ethtool operations are centralized in `libwx` versus implemented per-device elsewhere.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_hw.c`
Purpose: core hardware-management layer for register programming, mailbox/firmware host interface, EEPROM/NVM access, MAC/VLAN/filter programming, queue/RSS/flow-control setup, reset/stop/start, and shared statistics collection.

Important symbols/configuration:
- MDIO access: `wx_phy_read/write_reg_mdi_*` handle clause 22/45 via `WX_MSCA/WX_MSCC`.
- Firmware/management interface: `wx_host_interface_command` dispatches to semaphore-backed mailbox (`_s`) or ring mailbox (`_r`) paths depending on `WX_FLAG_SWFW_RING`.
- Address/filter control: `wx_set_rar`, `wx_clear_rar`, `wx_add_mac_filter`, `wx_del_mac_filter`, `wx_update_mc_addr_list`, `wx_set_vfta`.
- Datapath configuration: `wx_configure_tx`, `wx_configure_rx`, `wx_setup_mrqc`, `wx_setup_reta`, `wx_config_rss_field`, `wx_enable_rss`.
- Lifecycle/state: `wx_configure`, `wx_stop_adapter`, `wx_start_hw`, `wx_sw_init`, `wx_update_stats`, `wx_clear_hw_cntrs`, `wx_fc_enable`.

Dependencies:
- Includes `wx_lib.h`, `wx_sriov.h`, `wx_vf.h`; interacts with queue/ring objects allocated and driven in `wx_lib.c`.
- Calls helpers from `wx_lib.c` such as `wx_alloc_rx_buffers` and `wx_desc_unused`.
- Uses many hardware-specific register macros and flags from `wx_type.h`.

Integration role:
- This is the shared hardware backend under both control-plane and datapath code.
- `wx_ethtool.c` reads or updates state managed here; `wx_lib.c` depends on its queue/RSS/filter/interrupt programming functions.
- Exports a broad API surface for board drivers to assemble probe/open/reset/close flows.

Risks:
- Several flows are flag-driven and stateful (`WX_FLAG_*`, `WX_STATE_*`); correctness depends on consistent flag management across files.
- Firmware mailbox code has two distinct protocols with shared callers; buffer length/alignment rules are strict.
- Some logic is non-obvious or suspicious on close reading, e.g. `wx_clear_vmdq` tests zeroed masks after an early return condition, and `wx_get_channels` overwrites RSS queue count with FDIR indices when FDIR is enabled.
- Register programming paths frequently assume queue/vector arrays are already valid and populated.

Study notes:
- Best studied in subsystems: management/NVM, MAC/VLAN filters, RSS/queue programming, flow control, and stats.
- `wx_update_stats` is the main bridge between per-ring software counters and hardware MAC/RX/TX counters; it feeds both rtnl stats and ethtool stats.
- `wx_sw_init` is a good entry point for what shared state is initialized before device-specific setup.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_hw.h`
Purpose: exported declarations for the shared hardware-management layer in `wx_hw.c`.

Important symbols/configuration:
- Covers MDIO, interrupt control, flash/NVM, MAC/VLAN/filter control, RX mode/MTU, RSS, configure/start/stop/reset, MSI-X count discovery, software init, flow control, and stats maintenance.
- Exposes only public/shared entry points; internal helpers in `wx_hw.c` stay private.

Dependencies:
- Pulls in `<linux/phy.h>` and relies on visible shared structs like `struct wx`, `struct wx_ring`, `struct net_device`.

Integration role:
- Main hardware API consumed by higher-level driver files and by sibling modules like `wx_ethtool.c`, `wx_lib.c`, and `wx_ptp.c`.

Risks:
- Large API surface means call ordering matters; the header itself does not document sequencing constraints.

Study notes:
- Handy map of the common hardware services board-specific drivers can call.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_lib.c`
Purpose: shared datapath/runtime library: RX/TX fast paths, NAPI polling, DIM/adaptive interrupt moderation, interrupt/vector scheme setup, queue/ring resource management, feature negotiation, and service work scheduling.

Important symbols/configuration:
- Packet decode/receive path: `wx_ptype_lookup`, `wx_decode_ptype`, `wx_clean_rx_irq`, `wx_process_skb_fields`, checksum/VLAN/hash/RSC helpers.
- Transmit path: `wx_xmit_frame`, `wx_xmit_frame_ring`, `wx_tso`, `wx_tx_csum`, `wx_tx_map`, `wx_tx_ctxtdesc`.
- NAPI/interrupts: `wx_poll`, `wx_msix_clean_rings`, `wx_write_eitr`, `wx_configure_vectors`, `wx_init_interrupt_scheme`, `wx_clear_interrupt_scheme`.
- Resource management: `wx_setup_resources`, `wx_free_resources`, per-ring setup/free/clean helpers, page-pool setup, head write-back support.
- Feature plumbing: `wx_get_stats64`, `wx_set_features`, `wx_fix_features`, `wx_features_check`, `wx_set_ring`, service timer/work helpers.

Dependencies:
- Calls into `wx_hw.c` for hardware toggles and stats (`wx_intr_enable`, `wx_update_stats`, `wx_enable_rss`, etc.).
- Calls PTP RX/TX helpers from `wx_ptp.h`.
- Uses Linux networking subsystems extensively: NAPI, GRO, page_pool, DIM, checksum/GSO/VLAN helpers, PCI IRQ allocation.

Integration role:
- This is the shared data-plane engine beneath per-device netdev ops.
- It turns configured `struct wx_ring`/`struct wx_q_vector`/hardware registers into working RX/TX queues and interrupt handling.
- It also mediates feature changes from the netdev layer back into hardware resets or reconfiguration.

Risks:
- Fast-path correctness depends on subtle descriptor semantics, DMA sync ordering, and ring index bookkeeping.
- `wx_alloc_q_vector` appears to invert the default-ITR selection expression (`wx->tx_itr_setting ? default_itr : wx->tx_itr_setting` and same for RX), which reads like a likely bug or at least surprising logic.
- Error unwinding in TX mapping and ring resize is manual and easy to get wrong.
- Feature setters can trigger resets or partial live reconfiguration depending on flag combinations; order matters.

Study notes:
- Read RX path first (`wx_clean_rx_irq`) and TX path second (`wx_xmit_frame_ring`) to understand steady-state dataplane behavior.
- Interrupt scheme setup (`wx_set_num_queues` -> MSI-X acquisition -> q_vector allocation -> ring caching) explains how software queues map onto hardware indices.
- `wx_fix_features` documents an explicit policy: 802.1Q and 802.1ad stripping/insertion/filtering must be toggled in pairs.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_lib.h`
Purpose: public header for the shared datapath/runtime library in `wx_lib.c`.

Important symbols/configuration:
- Declares exported fast-path, interrupt, resource, stats, feature, ring-resize, and service-task helpers.
- Notably exposes `wx_xmit_frame`, interrupt-scheme setup/teardown, `wx_write_eitr`, `wx_setup_resources`, and feature/stat entry points.

Dependencies:
- Depends on visible netdev, timer, IRQ, and shared driver structures.

Integration role:
- Acts as the reusable common-library API for device-specific drivers to wire netdev ops, interrupt handling, and open/close flows around `libwx`.

Risks:
- Prototype-only header; sequencing and locking expectations live in the implementation.

Study notes:
- Good minimal checklist of what `libwx` provides beyond raw register programming.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_mbx.c`
Purpose: PF/VF mailbox transport for SR-IOV communication, including lock acquisition, message send/receive, ack polling, reset detection, and VF mailbox parameter initialization.

Important symbols/configuration:
- PF side: `wx_obtain_mbx_lock_pf`, `wx_write_mbx_pf`, `wx_read_mbx_pf`, `wx_check_for_{ack,msg,rst}_pf`.
- VF side: `wx_obtain_mbx_lock_vf`, `wx_write_mbx_vf`, `wx_read_mbx_vf`, `wx_read_posted_mbx`, `wx_write_posted_mbx`, `wx_check_for_{msg,rst}_vf`.
- Uses `wx->mbx` for mailbox size/address/timing and keeps a cached VF mailbox state in `wx->mbx.mailbox`.

Dependencies:
- Relies on mailbox register definitions from `wx_mbx.h` and shared MMIO helpers/macros from `wx_type.h`.
- Uses `readx_poll_timeout_atomic` for short mailbox/ack polling loops.

Integration role:
- This is the low-level SR-IOV messaging primitive; higher-level PF/VF control protocols build on top of it.
- `wx_init_mbx_params_vf` prepares VF-side state and allocates a single `vf_data_storage` object.

Risks:
- Lock acquisition is short and retry-based; heavy PF/VF contention can cause transient `-EBUSY`.
- The code assumes mailbox message size fits `mbx->size` and that caller-side message format/semantics are correct.
- `wx_init_mbx_params_vf` allocates `wx->vfinfo` even on VF side; ownership/lifetime must be handled carefully by callers.

Study notes:
- The file is transport-only: it does not interpret higher-level mailbox opcodes from `wx_mbx.h`.
- Posted mailbox helpers are the easiest path to understand the expected VF request/ack handshake.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_mbx.h`
Purpose: mailbox register definitions, PF/VF message constants, API revision enums, and public prototypes for the SR-IOV mailbox helpers.

Important symbols/configuration:
- Register layout/macros for PF and VF mailbox windows: `WX_PXMAILBOX`, `WX_VXMAILBOX`, `WX_PXMBMEM`, `WX_VXMBMEM`, `WX_MBVFICR`, `WX_VFLRE`.
- Message flags and API metadata: `WX_VT_MSGTYPE_*`, `WX_VT_MSGINFO_*`, `enum wx_pfvf_api_rev`.
- VF command opcodes such as `WX_VF_RESET`, `WX_VF_SET_MAC_ADDR`, `WX_VF_GET_QUEUES`, `WX_VF_GET_RETA`, `WX_VF_GET_RSS_KEY`, `WX_VF_GET_LINK_STATE`.
- Exposes both PF-side and VF-side mailbox function prototypes.

Dependencies:
- Shared with `wx_mbx.c` and any higher-level PF/VF control logic.

Integration role:
- Defines the ABI between PF and VF halves of the driver, at least at transport/opcode level.

Risks:
- Opcode list is only the contract surface; validation/policy are elsewhere.
- `WX_VXMAILBOX_SIZE` being 15 means callers must be disciplined about message packing.

Study notes:
- This header is the best concise reference for what VF control operations exist in the visible subset.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ptp.c`
Purpose: PTP/PHC support, including cyclecounter/timecounter management, TX/RX hardware timestamping, overflow/watchdog handling, PPS output, and netdev hwtstamp configuration.

Important symbols/configuration:
- Timebase core: `wx_ptp_readtime`, `wx_ptp_read`, `wx_ptp_reset_cyclecounter`, `wx_ptp_reset`, `wx_ptp_timecounter_cyc2time`.
- PTP clock callbacks: `wx_ptp_adjfine`, `wx_ptp_adjtime`, `wx_ptp_gettimex64`, `wx_ptp_settime64`, `wx_ptp_do_aux_work`.
- Timestamp mode/control: `wx_ptp_set_timestamp_mode`, `wx_hwtstamp_get`, `wx_hwtstamp_set`, `wx_ptp_rx_hwtstamp`, TX timestamp helpers and timeout handling.
- PPS/per-out support: `wx_ptp_trigger_calc`, `wx_ptp_setup_sdp`, `wx_ptp_feature_enable`, `wx_ptp_check_pps_event`.
- Device-type/link-speed-specific constants drive increment/shifts (`WX_INCVAL_*`, `WX_INCVAL_SHIFT_*`).

Dependencies:
- Uses `wx_set_pps` from `wx_hw.c` and register access helpers from the common hardware layer.
- Interacts with the TX datapath in `wx_lib.c` via `WX_STATE_PTP_TX_IN_PROGRESS`, `wx->ptp_tx_skb`, and ethtool exposure via `wx_ethtool.c`.

Integration role:
- Bridges hardware timestamp registers to Linux PTP clock and socket timestamp APIs.
- Also maintains driver-visible counters consumed by ethtool (`tx_hwtstamp_*`, `rx_hwtstamp_cleared`).

Risks:
- Timestamping is stateful and split across datapath, watchdog work, and config paths; stale `ptp_tx_skb` or uncleared register-valid bits are explicitly handled as failure cases.
- RX timestamp support distinguishes “enabled” from “timestamp in register”; hardware mode limitations are enforced in `wx_ptp_set_timestamp_mode`.
- Cyclecounter configuration depends on MAC type and link speed; incorrect speed state would distort time.

Study notes:
- The file is careful about concurrency: `seqlock` protects cyclecounter/timecounter updates and conversions.
- `wx_ptp_do_aux_work` is the periodic maintenance hub: TX completion polling, overflow prevention, RX hang clearing, TX hang clearing.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_ptp.h`
Purpose: public prototypes for shared PTP helpers.

Important symbols/configuration:
- Declares PPS event handling, cyclecounter reset, full PTP init/reset/suspend/stop lifecycle, RX timestamp extraction, and hwtstamp get/set entry points.

Dependencies:
- Consumed by shared datapath/control code that needs to initialize or invoke PTP behavior.

Integration role:
- Narrow API boundary from the common PTP implementation into the rest of the driver stack.

Risks:
- Behavioral assumptions, especially around device running state and timestamp mode persistence, are in `wx_ptp.c`, not visible from the header.

Study notes:
- Small surface area; most PTP complexity is intentionally hidden in the implementation.
