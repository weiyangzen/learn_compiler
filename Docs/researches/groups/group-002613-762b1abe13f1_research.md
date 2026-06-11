## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_hw.c`
- Purpose: low-level NetXen/QLogic hardware access layer. It abstracts P2 vs P3 register/memory mapping, firmware command submission, MAC/promiscuous/multicast programming, flash/MAC reads, MTU/link/WoL helpers, and firmware minidump capture.
- Important symbols/configuration:
  - Addressing/windowing: `crb_128M_2M_map`, `crb_hub_agt[]`, `netxen_nic_pci_get_crb_addr_2M()`, `netxen_nic_pci_set_crbwindow_128M()`, `netxen_nic_pci_set_crbwindow_2M()`, `netxen_nic_pci_mem_{read,write}_{128M,2M}()`.
  - HW ops binding: `netxen_setup_hwops()` fills adapter function pointers (`crb_read/write`, `pci_mem_read/write`, `set_promisc`, `set_multi`, `macaddr_set`, `set_mtu`, `phy_read/write`) based on chip revision.
  - Firmware command path: `netxen_send_cmd_descs()` writes synthetic command descriptors into TX ring; P3 control operations like `netxen_config_intr_coalesce()`, `netxen_config_hw_lro()`, `netxen_config_rss()`, `netxen_config_ipaddr()`, `netxen_linkevent_request()` all build `nx_nic_req_t` and send through it.
  - MAC/filter programming splits by generation: P2 uses direct NIU register programming; P3 uses firmware MAC events plus `adapter->mac_list`.
  - Dump path: `netxen_parse_md_template()` dispatches template entry types to helpers such as `netxen_md_rdmem()`, `netxen_md_rdrom()`, `netxen_md_L1Cache()`, `netxen_md_L2Cache()`, then `netxen_dump_fw()` allocates/stores the capture.
- Dependencies: Linux MMIO/PCI/DMA primitives, list APIs, timing/sleep helpers, and many opaque register/macro/type definitions from `netxen_nic.h` plus this header.
- Integration role: this file is the driver’s hardware backend. Higher layers in `netxen_nic_main.c` and `netxen_nic_init.c` rely on the function pointers and helpers here for all direct device/firmware interaction.
- Risks:
  - Heavy reliance on magic offsets/bitfields and revision-specific behavior; easy to break P2/P3 compatibility.
  - Locking is subtle: `crb_lock`, `mem_lock`, `crb_win_lock()` and window flips guard shared MMIO apertures.
  - `netxen_send_cmd_descs()` reuses the TX ring for control traffic; queue-full handling and adapter-up checks are critical.
  - Minidump parser trusts firmware template structure enough to walk variable entries and touch hardware repeatedly; malformed templates can truncate/skip capture.
- Study notes: follow the call chain from `netxen_setup_hwops()` first, then read the P2/P3 MAC paths, then the CRB/memory windowing helpers. The minidump engine is largely a small interpreter over firmware-provided entry records.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_hw.h`
- Purpose: hardware-facing macro/type header for NetXen NIC register bit manipulation and CRB map metadata.
- Important symbols/configuration:
  - PHY/MAC register bit helpers for GbE/XG paths: `netxen_gb_*`, `netxen_xg_*`, `netxen_get_phy_speed()`, `netxen_get_phy_link()`, `NETXEN_NIU_*` MII register numbers.
  - Promiscuous mode constants: `NETXEN_NIU_NON_PROMISC_MODE`, `NETXEN_NIU_PROMISC_MODE`, `NETXEN_NIU_ALLMULTI_MODE`.
  - CRB translation metadata structs: `crb_128M_2M_sub_block_map_t`, `crb_128M_2M_block_map_t`.
- Dependencies: consumed primarily by `netxen_nic_hw.c`; assumes register constants from `netxen_nic.h`.
- Integration role: provides the inline bitfield vocabulary used to decode link/PHY state and to define the CRB 128M-to-2M mapping table shape.
- Risks:
  - Macros mutate arguments in place; callers must avoid expressions with side effects.
  - Bitfield helpers encode hardware contract directly, so stale definitions would silently misprogram hardware.
- Study notes: this header is mostly a glossary. The two most important parts are the PHY status helpers used by link handling and the CRB map types used to build the large static translation table.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_init.c`
- Purpose: initialization/resource-management code for NetXen RX/TX software rings, ROM access, firmware image validation/loading, and early firmware bring-up sequencing.
- Important symbols/configuration:
  - Resource lifecycle: `netxen_alloc_sw_resources()`, `netxen_free_sw_resources()`, `netxen_release_{rx,tx}_buffers()`.
  - ROM/flash access: `netxen_wait_rom_done()`, `do_rom_fast_read()`, `netxen_rom_fast_read[_words]()`.
  - CRB initialization from ROM: `netxen_pinit_from_rom()` reads `{addr,data}` pairs, decodes internal CRB addresses with `netxen_decode_crb_addr()`, skips revision-specific dangerous registers, then writes init values.
  - Unified firmware image handling: `nx_get_table_desc()`, `netxen_nic_validate_*()`, `nx_get_data_desc()`, `nx_get_fw_version()`, `nx_get_bios_version()`.
  - Firmware policy: `netxen_need_fw_reset()`, `netxen_check_flash_fw_compatibility()`, `netxen_request_firmware()`, `netxen_load_firmware()`, `netxen_phantom_init()`, `netxen_init_firmware()`.
  - RX/TX datapath helpers shared with main file: receive buffer allocation/posting, status ring processing, firmware message handling, command completion cleanup.
- Dependencies: Linux skb/DMA/NAPI/list APIs; firmware blob API; opaque NIC register/layout macros and descriptor types from `netxen_nic.h`.
- Integration role: sits between probe/open logic and the hardware backend. `netxen_nic_main.c` uses it to allocate rings, validate/load firmware, and process RX/TX completions.
- Risks:
  - Firmware image parsing is boundary-checked, but uses many raw offsets/casts into the firmware buffer.
  - `netxen_pinit_from_rom()` contains extensive revision-specific skip rules; regressions here can brick bring-up.
  - RX posting and completion paths depend on exact ring producer/consumer semantics and DMA unmap discipline.
- Study notes: split reading into three themes: ring resource code, firmware image validation/loading, and runtime RX/TX completion handling. `netxen_need_fw_reset()` is the key policy gate for when file firmware replaces flash-resident firmware.

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_main.c`
- Purpose: top-level PCI/netdev driver for NetXen. It owns probe/remove, interrupt/NAPI setup, netdev ops, firmware lifecycle orchestration, health monitoring/reset recovery, and sysfs diagnostics.
- Important symbols/configuration:
  - Module surface: PCI ID table, `module_param(auto_fw_reset, ...)`, `MODULE_FIRMWARE(NX_UNIFIED_ROMIMAGE_NAME)`.
  - Device bring-up/tear-down: `netxen_nic_probe()`, `netxen_start_firmware()`, `netxen_nic_attach()`, `__netxen_nic_up()`, `__netxen_nic_down()`, `netxen_nic_remove()`.
  - Interrupt model: INTx/MSI/MSI-X selection in `netxen_setup_intr()`, handlers `netxen_intr()`, `netxen_msi_intr()`, `netxen_msix_intr()`, NAPI poll `netxen_nic_poll()`.
  - TX path: `netxen_nic_xmit_frame()` builds command descriptors, maps DMA, invokes `netxen_tso_check()` for checksum/TSO/VLAN handling, and advances the firmware producer doorbell.
  - Recovery/health: `netxen_check_health()`, `netxen_fw_poll_work()`, `netxen_tx_timeout_task()`, `netxen_detach_work()`, `netxen_fwinit_work()`, plus shared device-state registers via `NX_CRB_DEV_STATE` / refcount helpers.
  - Diagnostics/sysfs: `diag_mode`, binary `crb`/`mem`/`dimm` files, and `bridged_mode`.
  - Optional IPv4 address synchronization under `CONFIG_INET`: notifier-based `netxen_config_ipaddr()` updates.
- Dependencies: everything in the NetXen stack (`netxen_nic_hw.c`, `netxen_nic_init.c`, unseen `netxen_nic.h`), plus PCI/netdev/NAPI/notifier/sysfs kernel subsystems.
- Integration role: this is the orchestration layer that wires PCI resources, hardware ops, firmware policy, datapath ring management, and user-visible netdev behavior together.
- Risks:
  - Complex state machine around `__NX_RESETTING`, `NX_CRB_DEV_STATE`, delayed work, and multi-function firmware ownership.
  - Probe/open paths interleave hardware setup, firmware load, netdev registration, and async polling; partial-failure cleanup must stay exact.
  - Sysfs `crb`/`mem` access exposes raw hardware access when `diag_mode` is enabled.
  - TX fast path is descriptor-dense and sensitive to fragment limits, ring availability, and DMA unwind correctness.
- Study notes: trace control flow from `probe()` to `start_firmware()` to `attach()/up()`. For failure handling, read the delayed-work reset path as a separate state machine. The IPv4 notifier code is optional but important for firmware destination-IP programming.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/Makefile`
- Purpose: Kbuild manifest for the `qed` driver object.
- Important symbols/configuration:
  - Base object list under `qed-y` builds the common NIC core.
  - Feature-gated additions: `CONFIG_QED_FCOE`, `CONFIG_QED_ISCSI`, `CONFIG_QED_LL2`, `CONFIG_QED_OOO`, `CONFIG_QED_NVMETCP`, `CONFIG_QED_RDMA`, `CONFIG_QED_SRIOV`.
- Dependencies: Linux Kbuild config symbols decide which protocol/offload components are linked into `qed.o`.
- Integration role: documents the driver’s modular decomposition and compile-time feature matrix.
- Risks:
  - Feature combinations change object composition substantially; ABI/behavior depends on kernel config.
  - `qed.h` structures contain many `#ifdef CONFIG_QED_*` fields that must match these build selections.
- Study notes: use this file to understand subsystem boundaries before reading sources; it shows `qed_chain.c` is a common core utility, while RDMA/SR-IOV/NVMeTCP are optional layers.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed.h`
- Purpose: central internal header for the `qed` driver, defining device/hwfn state, resource enums, tunnel/QM/DMAE metadata, feature flags, register-access macros, and common prototypes.
- Important symbols/configuration:
  - High-level topology/state: `struct qed_dev`, `struct qed_hwfn`, `struct qed_hw_info`.
  - Personalities and capabilities: `enum qed_pci_personality`, `enum qed_dev_cap`, personality helper macros (`QED_IS_RDMA_PERSONALITY`, etc.).
  - Resource accounting: `enum qed_resources`, `enum QED_FEATURE`, `resc_start/resc_num`, `feat_num`.
  - Interrupt/DMA/QM/tunnel support: `struct qed_int_params`, `struct qed_dmae_info`, `struct qed_qm_info`, `struct qed_tunnel_info`, `struct qed_tunn_*`.
  - BAR/register access helpers: `REG_RD/WR`, `DOORBELL`, `qed_db_addr()`, `qed_db_addr_vf()`.
  - Recovery/debug plumbing: `struct qed_db_recovery_info`, `dbg_features`, `slowpath_wq` fields, many recovery/helper prototypes.
- Dependencies: kernel core types plus local HSI/debug/MFW headers (`qed_hsi.h`, `qed_dbg_hsi.h`, `qed_mfw_hsi.h`, `qed_debug.h`) and exported Linux qed interface headers.
- Integration role: shared contract across virtually all `qed` compilation units. It defines the in-memory model of a QED device and the helper API surface used by subsystems.
- Risks:
  - Very large cross-module state structs; field changes have broad fallout.
  - Many macros assume exact HSI field layouts and BAR mappings.
  - Mixed conditional compilation (`CONFIG_QED_LL2`, `CONFIG_QED_SRIOV`) means structure layout and behavior vary by config.
- Study notes: start with `struct qed_dev` and `struct qed_hwfn`, then map enums/macros back to the Makefile feature list. `qed_chain.c` mainly depends on general device/DMA access from this header family, not the full protocol stack.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_chain.c`
- Purpose: generic DMA-backed ring/chain allocator for QED, supporting three storage modes: single-page, linked-by-next-pointer, and page-block-list (PBL).
- Important symbols/configuration:
  - Initialization core: `qed_chain_init()` computes `elem_per_page`, `usable_per_page`, masks, `capacity`, `size`, and notes whether an external PBL was supplied.
  - Mode-specific allocation/free: `qed_chain_alloc_{single,next_ptr,pbl}()`, `qed_chain_free_{single,next_ptr,pbl}()`.
  - Safety checks: `qed_chain_alloc_sanity_check()` ensures the actual page-rounded chain size fits the selected counter width (`U16` vs `U32`).
  - PBL handling: internal or external PBL table via `chain->pbl_sp.table_{virt,phys}` and per-page bookkeeping in `chain->pbl.pp_addr_tbl`.
  - Next-pointer mode writes trailer elements through `qed_chain_init_next_ptr_elem()` and loops the last page back to the first.
- Dependencies: Linux DMA coherent allocation APIs, `vzalloc/vfree`, chain definitions/macros from `<linux/qed/qed_chain.h>`, and debug logging via `qed_dev_api.h`.
- Integration role: reusable infrastructure for hardware queues/contexts elsewhere in QED; it encapsulates page layout and DMA address bookkeeping independent of specific protocol logic.
- Risks:
  - Allocation partially succeeds page-by-page; callers rely on `qed_chain_free()` for unwind correctness.
  - Arithmetic around page counts and sizes is carefully guarded, but wrong `elem_size/page_size/mode` inputs would corrupt queue geometry.
  - `NEXT_PTR` mode embeds metadata in unusable elements, so consumers must honor `usable_per_page`.
- Study notes: understand the three modes first; the rest of the file is mostly symmetric alloc/free logic. The key conceptual distinction is whether hardware walks the chain through inline next pointers or through an external PBL.
