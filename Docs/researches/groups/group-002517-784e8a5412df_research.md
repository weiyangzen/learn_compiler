## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_main.c`

- Purpose: primary Intel `igc` PCI Ethernet driver body. It binds PCI IDs to the adapter, exposes `net_device_ops`, manages queue/ring lifecycle, interrupt setup, RX/TX fast paths, XDP/AF_XDP, TSN/PTP integration, suspend/resume, and PCI error recovery.
- Important entry points and structure:
  - PCI lifecycle: `igc_probe`, `igc_remove`, `igc_shutdown`, `igc_resume`, `igc_runtime_suspend`, `igc_io_error_detected`/`igc_io_slot_reset`/`igc_io_resume`.
  - Netdev lifecycle: `igc_open`/`__igc_open`, `igc_close`/`__igc_close`, `igc_up`, `igc_down`, `igc_change_mtu`, `igc_set_mac`, `igc_set_features`, `igc_get_stats64`.
  - HW bring-up: `igc_reset`, `igc_configure`, `igc_setup_rctl`, `igc_setup_tctl`, `igc_setup_mrqc`, `igc_configure_rx_ring`, `igc_configure_tx_ring`.
  - Queue/vector allocation: `igc_init_interrupt_scheme`, `igc_set_interrupt_capability`, `igc_alloc_q_vectors`, `igc_assign_vector`, `igc_configure_msix`.
- RX/TX datapath:
  - TX uses descriptor rings with per-buffer type tagging: `IGC_TX_BUFFER_TYPE_SKB`, `XDP`, `XSK`. Key helpers: `igc_xmit_frame_ring`, `igc_tso`, `igc_tx_csum`, `igc_tx_map`, `igc_clean_tx_irq`.
  - RX has two distinct paths: page-shared SKB build/copy path (`igc_clean_rx_irq`) and AF_XDP zero-copy path (`igc_clean_rx_irq_zc`).
  - Memory ordering is explicit and important: `wmb`, `dma_rmb`, `smp_mb`, `smp_rmb` appear around descriptor ownership transitions.
- XDP/AF_XDP integration:
  - Program attach/setup via `igc_bpf`, `igc_xdp_set_prog`, `igc_xdp_setup_pool`.
  - XDP actions are handled in `__igc_xdp_run_prog`; results are encoded as `IGC_XDP_*`.
  - AF_XDP zero-copy uses `xsk_buff_pool`, `igc_alloc_rx_buffers_zc`, `igc_xdp_xmit_zc`, `igc_xsk_wakeup`, and exposes TX metadata ops via `igc_xsk_tx_metadata_ops`.
  - Driver also exposes XDP metadata callbacks (`igc_xdp_metadata_ops`) for RX hash/timestamp.
- TSN/PTP and traffic-control role:
  - TSN/Qbv/ETF/CBS/MQPRIO are wired through `ndo_setup_tc` and helpers like `igc_tsn_enable_qbv_scheduling`, `igc_tsn_enable_launchtime`, `igc_tsn_enable_cbs`, `igc_tsn_enable_mqprio`.
  - Launch-time support threads through TX context descriptors and optional empty-frame insertion (`igc_tx_launchtime`, `igc_insert_empty_frame`).
  - PTP timestamps affect both SKB and XSK paths; locks like `ptp_tx_lock` guard scarce hardware timestamp registers.
- Filtering and classification:
  - Implements MAC, VLAN priority, ethertype, and flex/NFC rule programming in hardware.
  - Rule bookkeeping is software-managed via `adapter->nfc_rule_list` with hardware enable/disable helpers such as `igc_add_mac_filter`, `igc_add_etype_filter`, `igc_add_flex_filter`, `igc_enable_nfc_rule`.
- Dependencies visible here:
  - Core kernel networking (`net_device`, NAPI, GRO, ethtool, VLAN, skb helpers).
  - PCI/MSI/MSI-X, PM runtime, timer/workqueue APIs.
  - BPF/XDP/AF_XDP (`bpf_prog_run_xdp`, `xdp_do_redirect`, `xsk_*`).
  - Internal driver modules via `igc.h`, `igc_hw.h`, `igc_tsn.h`, `igc_xdp.h`; many hardware-specific operations are delegated through `hw->mac.ops`, `hw->phy.ops`, and external helpers such as `igc_ptp_*`, `igc_tsn_offload_apply`, `igc_fpe_*`.
- Risks and sharp edges:
  - Ring state is highly stateful; bugs in `next_to_use/clean/alloc` handling or cleanup ordering would corrupt DMA ownership.
  - Multiple concurrent domains interact: NAPI, IRQ, workqueues, timers, runtime PM, reset paths, XDP TX locks, and TSN gate state.
  - MSI-X fallback path in `igc_request_irq` reinitializes queues/resources mid-open; this is easy to regress.
  - TSN schedule validation is intentionally restrictive for i225 and depends on exact timing semantics; visible comments document hardware limitations.
  - `igc_set_features` mutates `netdev->features` directly before reset/reinit; feature transitions and NFC rule flushing are tightly coupled.
- Study notes:
  - Read this file by subsystem, not linearly: probe/init, ring alloc/config, TX path, RX path, IRQ/NAPI, filters, TSN/PTP, PM/error recovery.
  - The most ABI/hardware-relevant logic is descriptor programming, register sequencing, interrupt vector mapping, and offload metadata encoding.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_nvm.c`

- Purpose: low-level NVM/EEPROM helpers for reading via hardware registers, deriving MAC address, and validating/updating the NVM checksum.
- Important symbols:
  - `igc_poll_eerd_eewr_done`: polls `IGC_EERD` or `IGC_EEWR` until `IGC_NVM_RW_REG_DONE`.
  - `igc_read_nvm_eerd`: bounded read path using the EERD register interface.
  - `igc_read_mac_addr`: reconstructs MAC address from RAR0 (`IGC_RAL(0)`, `IGC_RAH(0)`), not directly from EEPROM contents.
  - `igc_validate_nvm_checksum` and `igc_update_nvm_checksum`: checksum over words `0..NVM_CHECKSUM_REG`.
- Dependencies:
  - Internal hardware abstractions from `igc_mac.h` / `igc_nvm.h`.
  - Register I/O macros `rd32`/`wr32`.
  - Function-pointer based NVM backend through `hw->nvm.ops.read` and `hw->nvm.ops.write`.
- Integration role:
  - `igc_probe` in `igc_main.c` calls into NVM validation logic before accepting the device.
  - MAC initialization in probe can fall back to `hw->mac.ops.read_mac_addr`, which this file implements.
- Risks:
  - Polling is synchronous and busy-wait based (`100000` attempts with `udelay(5)`), so failures can be slow and CPU-expensive.
  - Bounds checking in `igc_read_nvm_eerd` is correct but strict; callers must already know word-based offsets and sizes.
  - Checksum logic assumes the device-specific checksum contract `NVM_SUM`; that convention is hardware-coupled.
- Study notes:
  - This file is intentionally small and register-centric.
  - The split between “read MAC from RAR” and “validate/update EEPROM checksum via NVM ops” is worth noting: not all MAC-related reads go through the same path.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_nvm.h`

- Purpose: public header for the NVM helper surface used elsewhere in the driver.
- Exported API:
  - `igc_read_mac_addr`
  - `igc_read_nvm_eerd`
  - `igc_validate_nvm_checksum`
  - `igc_update_nvm_checksum`
- Dependencies/configuration:
  - Relies on `struct igc_hw` and integer typedefs being visible from prior includes; this header itself is minimal and carries no local includes.
- Integration role:
  - Defines the NVM-facing contract used by MAC/probe code and hardware-op tables.
- Risks:
  - No inline documentation beyond prototypes; semantic details live in `igc_nvm.c` and call sites.
  - The header does not declare polling helpers, keeping them private to the translation unit.
- Study notes:
  - This is a narrow interface header; the meaningful behavior is entirely in `igc_nvm.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_phy.c`

- Purpose: PHY-side control helpers for reset, ID/link detection, copper autonegotiation, MDIC/XMDIO register access, and GPY-specific register plumbing.
- Important symbols:
  - Reset/power/link primitives: `igc_check_reset_block`, `igc_phy_hw_reset`, `igc_phy_has_link`, `igc_power_up_phy_copper`, `igc_power_down_phy_copper`.
  - Bring-up path: `igc_setup_copper_link` -> `igc_copper_link_autoneg` -> `igc_phy_setup_autoneg` -> `igc_wait_autoneg`.
  - Register accessors:
    - Clause 22 style via `igc_read_phy_reg_mdic` / `igc_write_phy_reg_mdic`.
    - XMDIO/MMD via `__igc_access_xmdio_reg`, `igc_read_xmdio_reg`, `igc_write_xmdio_reg`.
    - GPY wrapper API via `igc_read_phy_reg_gpy` / `igc_write_phy_reg_gpy`, which dispatches between MDIC and XMDIO based on encoded offset bits.
  - Info helpers: `igc_get_phy_id`, `igc_read_phy_fw_version`, `igc_check_downshift`.
- Dependencies:
  - `igc_phy.h` and transitively `igc_mac.h`.
  - PHY access is mediated through `hw->phy.ops.*` callbacks for semaphore acquisition and register I/O.
  - Uses standard MII register/constants plus driver-specific GPY/MMD encodings and MAC-side registers like `IGC_MDIC`, `IGC_CTRL`, `IGC_I225_PHPM`.
- Integration role:
  - `igc_main.c` uses these helpers during reset/open/close/watchdog/link maintenance.
  - This file provides the concrete PHY operations that higher-level MAC/driver code depends on for autoneg, link validation, and firmware/version reads.
- Risks:
  - Many flows are polling-based with micro/millisecond delays; failures here directly lengthen open/reset paths.
  - `igc_phy_hw_reset` explicitly suppresses `IGC_ERR_BLK_PHY_RESET` by converting it to success, which is intentional but easy to misread.
  - Autoneg advertisement logic rewrites multiple registers and mixes speed/duplex bits with flow-control advertisement; incorrect masks would change link partner negotiation behavior.
  - GPY access relies on encoded `offset` format (`FIELD_GET(GPY_MMD_MASK, offset)`); callers must provide the expected composite register IDs.
- Study notes:
  - The key architectural pattern is “generic higher-level flow, hardware-specific low-level ops”: this file mostly sequences `phy->ops` rather than owning the bus transport itself.
  - For link bring-up research, the most relevant functions are `igc_setup_copper_link`, `igc_phy_setup_autoneg`, and `igc_phy_has_link`.

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_phy.h`

- Purpose: exported PHY helper declarations for the rest of the driver.
- Exported API groups:
  - Reset/link/power: `igc_check_reset_block`, `igc_phy_hw_reset`, `igc_phy_has_link`, `igc_setup_copper_link`, `igc_power_up_phy_copper`, `igc_power_down_phy_copper`.
  - Identification/info: `igc_get_phy_id`, `igc_check_downshift`, `igc_read_phy_fw_version`.
  - Register access: `igc_write_phy_reg_gpy`, `igc_read_phy_reg_gpy`.
- Dependencies/configuration:
  - Includes `igc_mac.h`, so consumers get the `igc_hw` type and related definitions through that dependency.
- Integration role:
  - Serves as the visible PHY control contract used by the main driver and hardware-init code.
- Risks:
  - The header exposes GPY-specific accessors without documenting the encoded offset convention; that detail must be learned from `igc_phy.c`.
- Study notes:
  - Like `igc_nvm.h`, this header is intentionally thin; the operational detail is in the implementation file.
