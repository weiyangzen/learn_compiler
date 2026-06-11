## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_main.c`

**Purpose:**  
This chunk is the main implementation body for the QLogic/Broadcom `bnx2x` PCI Ethernet driver, covering device identity, firmware naming, module parameters, low-level register/DMAE helpers, interrupt handling, slowpath/event handling, link management, FLR cleanup, hardware initialization, queue setup/teardown, MCP mailbox interaction, diagnostics, and memory allocation for PF/CNIC-related resources.

**Important symbols and configuration:**
- Module metadata and firmware names:
  - `FW_FILE_NAME_E1`, `FW_FILE_NAME_E1H`, `FW_FILE_NAME_E2`
  - `_V15` variants
  - `MODULE_FIRMWARE(...)`
- Module parameters:
  - `num_queues`
  - `disable_tpa`
  - `int_mode`
  - `dropless_fc`
  - `mrrs`
  - `debug`
- PCI/device mapping:
  - `enum bnx2x_board_type`
  - `board_info[]`
  - `bnx2x_pci_tbl[]`
  - `MODULE_DEVICE_TABLE(pci, bnx2x_pci_tbl)`
- Global workqueues:
  - `bnx2x_wq`
  - `bnx2x_iov_wq`
- DMAE helpers:
  - `bnx2x_dmae_opcode()`
  - `bnx2x_prep_dmae_with_comp()`
  - `bnx2x_issue_dmae_with_comp()`
  - `bnx2x_write_dmae()`
  - `bnx2x_read_dmae()`
- Interrupt paths:
  - `bnx2x_interrupt()`
  - `bnx2x_msix_sp_int()`
  - `bnx2x_int_enable()`
  - `bnx2x_int_disable_sync()`
  - HC/IGU-specific enable/disable helpers
- Slowpath/event handling:
  - `bnx2x_sp_post()`
  - `bnx2x_sp_event()`
  - `bnx2x_eq_int()`
  - `bnx2x_sp_task()`
- Link and MCP interaction:
  - `bnx2x_fw_command()`
  - `bnx2x_initial_phy_init()`
  - `bnx2x_link_set()`
  - `bnx2x__link_status_update()`
  - `bnx2x_handle_afex_cmd()`
  - `bnx2x_handle_drv_info_req()`
- Hardware lifecycle:
  - `bnx2x_init_hw_common()`
  - `bnx2x_init_hw_common_chip()`
  - `bnx2x_init_hw_port()`
  - `bnx2x_init_hw_func()`
  - `bnx2x_reset_func()`
  - `bnx2x_reset_port()`
- Queue setup:
  - `bnx2x_init_eth_fp()`
  - `bnx2x_setup_queue()`
  - `bnx2x_setup_tx_only()`
  - `bnx2x_stop_queue()`
- Memory/firmware:
  - `bnx2x_alloc_mem()`
  - `bnx2x_free_mem()`
  - `bnx2x_gunzip_init()`
  - `bnx2x_gunzip()`
  - `bnx2x_gunzip_end()`

**Dependencies:**  
The file depends heavily on Linux kernel PCI, networking, DMA, interrupt, workqueue, firmware, zlib, VLAN, checksum, VXLAN, and ethtool APIs. Driver-local dependencies include `bnx2x.h`, `bnx2x_init.h`, `bnx2x_init_ops.h`, `bnx2x_cmn.h`, `bnx2x_vfpf.h`, `bnx2x_dcb.h`, `bnx2x_sp.h`, and firmware header definitions from `bnx2x_fw_file_hdr.h`. Hardware access is abstracted through macros such as `REG_RD`, `REG_WR`, `SHMEM_RD`, `SHMEM_WR`, `MF_CFG_RD`, `EMAC_WR`, and chip-mode predicates like `CHIP_IS_E1x()`, `IS_PF()`, `IS_VF()`, `IS_MF()`, and `CNIC_SUPPORT()`.

**Integration role:**  
This file is the central control plane for the driver. It binds PCI IDs to supported adapters, coordinates firmware loading and decompression, initializes hardware blocks in common/port/function phases, configures interrupt delivery through HC or IGU, creates status blocks and queues, posts slowpath ramrods, services event-ring completions, handles MCP mailbox events, manages link state, supports SR-IOV/VF paths, and performs crash/parity diagnostics. It connects the kernel netdev model to device firmware state machines and hardware register programming.

**Risks and sharp edges:**
- Many register operations are chip-generation-specific; incorrect `CHIP_IS_*`, port, function, or path assumptions can corrupt unrelated functions or ports.
- DMAE paths require strict locking and completion polling. `bnx2x_issue_dmae_with_comp()` uses `spin_lock_bh()` because callers may run from syscall or bottom-half contexts.
- Slowpath ring accounting uses atomics plus memory barriers. Misordering around `cq_spq_left`, `eq_spq_left`, producer writes, or completion handling can lose ramrods or deadlock queue transitions.
- Interrupt handling has separate HC and IGU flows, MSI-X/MSI/INTx differences, and special VF constraints. `bnx2x_set_int_mode()` rejects VF non-MSI-X modes.
- Recovery and parity paths mutate global hardware state and may schedule reset work. `BNX2X_STOP_ON_ERROR` changes behavior substantially, often escalating to panic-style diagnostics.
- MCP mailbox commands are synchronous and timeout-based; firmware non-response triggers dumps and zero return codes.
- The chunk ends mid-function at `bnx2x_func_wait_started()`, so unload/recovery behavior after that point is incomplete in this view.

**Study notes:**
- Read this as a hardware state-machine coordinator: common init sets chip-wide blocks, port init sets per-port blocks, and function init sets PF-specific resources.
- Queue setup is split into queue object state transitions: `INIT`, `SETUP`, optional `SETUP_TX_ONLY`, then halt/terminate/CFC delete on teardown.
- Status block handling is central: fastpath queues use per-FP status blocks, while slowpath/default events use the default status block and event ring.
- MCP/shared-memory interaction drives link, bandwidth, AFEX, DCBX, EEE, driver-info, PMF, and unload coordination.
- The visible code is ABI/binary-tooling relevant because it encodes firmware file names, PCI IDs, DMA-visible structures, status block layout assumptions, context size assumptions, ILT line allocation, and exact register programming sequences.
