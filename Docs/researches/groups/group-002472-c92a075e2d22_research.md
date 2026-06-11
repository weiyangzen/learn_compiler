## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.c`
- **Purpose:** Owns NIC I/O lifecycle for queue pairs: alloc/free of NIC I/O state, doorbells, CI table DMA memory, SQ/RQ work queues, and hardware queue-context programming.
- **Important symbols/config:** `HINIC3_CI_TABLE_SIZE`, `HINIC3_Q_CTXT_MAX` batch limit, SQ/RQ context structs mirroring firmware layout, PFN/bitfield packing macros, default CI coalescing/drop thresholds, `WQ_PAGE_PFN`/`WQ_BLOCK_PFN`.
- **Dependencies/integration:** Calls into HW/firmware layers (`hinic3_set_func_svc_used_state`, `hinic3_cmdq_direct_resp`, `hinic3_set_root_ctxt`, `hinic3_set_ci_table`), WQ allocator (`hinic3_wq_create/destroy`), and NIC feature discovery. `hinic3_init_qps()` wires software queues to doorbell and CI memory prepared here.
- **Risks/study notes:** Context packing is hardware-ABI-sensitive; wrong endian/bit placement breaks queue bring-up. `clean_qp_offload_ctxt()` uses `||`, so the second cleanup only runs if the first succeeded. Queue init assumes queue 0 depths represent all queues when setting root context.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.h`
- **Purpose:** Public queue/doorbell interface for the HINIC3 NIC datapath.
- **Important symbols/config:** `struct hinic3_io_queue`, `struct hinic3_dyna_qp_params`, `struct hinic3_nic_io`, WQEBB size/shift constants, inline SQ CI/PI helpers, doorbell field macros, `hinic3_write_db()`.
- **Dependencies/integration:** Builds on `hinic3_wq.h`; consumed by TX/RX queue code and queue-context init. `cons_idx_addr` points into the coherent CI table allocated in `hinic3_nic_io.c`.
- **Risks/study notes:** `hinic3_write_db()` writes a packed 64-bit value via `writeq`; ordering and MMIO semantics matter. Doorbell address uses low PI bits as an address stride, so ring size/layout must match hardware expectations.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_pci_id_tbl.h`
- **Purpose:** Minimal PCI device ID definitions for HINIC3 PF/VF detection.
- **Important symbols/config:** `PCI_DEV_ID_HINIC3_PF`, `PCI_DEV_ID_HINIC3_VF`.
- **Dependencies/integration:** Expected to be referenced by PCI probe tables elsewhere in the driver.
- **Risks/study notes:** No match table here; this header is only a constant source.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_queue_common.c`
- **Purpose:** Generic queue-page geometry and DMA-page allocation helpers used by work queues.
- **Important symbols/config:** `hinic3_queue_pages_init()`, `hinic3_queue_pages_alloc()`, `hinic3_queue_pages_free()`. Geometry is stored as shifts rather than divisors.
- **Dependencies/integration:** Uses aligned DMA helpers from `hinic3_common.h`/HW layer; consumed by `hinic3_wq.c`.
- **Risks/study notes:** `num_pages = max(q_depth / elem_per_page, 1)` assumes clean divisibility/power-of-two queue construction from callers; otherwise page-count math could underrepresent required storage.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_queue_common.h`
- **Purpose:** Shared representation of queue backing pages plus indexed element lookup.
- **Important symbols/config:** `struct hinic3_queue_pages`, `get_q_element()`.
- **Dependencies/integration:** `get_q_element()` is the core accessor used by WQ, RX WQE, and TX descriptor code.
- **Risks/study notes:** The inline accessor assumes `num_pages` is a power of two and `elem_per_pg_shift` is valid; that contract comes from initialization logic, not from local validation.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rss.c`
- **Purpose:** RSS capability setup, default key/indirection allocation, and hardware programming.
- **Important symbols/config:** `hinic3_rss_cfg()`, `hinic3_set_rss_type()`, `hinic3_rss_cfg_hash_type()`, `hinic3_rss_cfg_hash_key()`, `hinic3_try_to_enable_rss()`. Default hash type is XOR and default flow types enable IPv4/IPv6 TCP/UDP.
- **Dependencies/integration:** Uses mailbox and command-queue management messages (`hinic3_send_mbox_to_mgmt`, `hinic3_cmdq_direct_resp`) and ethtool helpers for default indirection table generation. Updates `nic_dev->q_params.num_qps`.
- **Risks/study notes:** RSS enablement mutates queue-count selection; failures fall back to single-queue mode. `hinic3_set_hw_rss_parameters(..., 0)` programs RSS tables before later enabling RSS, so bring-up order matters.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rss.h`
- **Purpose:** Small public RSS control surface.
- **Important symbols/config:** `hinic3_rss_init`, `hinic3_rss_uninit`, `hinic3_try_to_enable_rss`, `hinic3_clear_rss_config`.
- **Dependencies/integration:** Called by broader NIC open/close or capability-probing paths.
- **Risks/study notes:** No state lives here; semantics depend entirely on `struct hinic3_nic_dev`.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rx.c`
- **Purpose:** RX queue allocation, page-pool backed buffer management, CQE/WQE wiring, NAPI receive path, checksum/VLAN/LRO handling.
- **Important symbols/config:** `HINIC3_RX_HDR_SIZE`, `HINIC3_RX_BUFFER_WRITE`, `rq_associate_cqes()`, `hinic3_rx_fill_buffers()`, `recv_one_pkt()`, `hinic3_rx_poll()`. Uses page fragments for receive buffers and copies only small headers into the linear area.
- **Dependencies/integration:** Consumes `struct hinic3_io_queue`/RQ WQ pages from NIC I/O code, CQE/WQE formats from `hinic3_rx.h`, page-pool APIs, GRO, VLAN helpers, and doorbell writes from `hinic3_nic_io.h`.
- **Risks/study notes:** Buffer refill logic depends on `delta`, `next_to_update`, and `next_to_alloc` staying coherent. LRO throttling uses `num_wqe` vs `lro_replenish_thld`; mis-sizing can starve replenishment. Stats fields are initialized but not updated in the visible fast path.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_rx.h`
- **Purpose:** RX ABI and software queue definitions.
- **Important symbols/config:** CQE bitfield extractors, `struct hinic3_rq_cqe`, `struct hinic3_rq_wqe`, `struct hinic3_rx_info`, `struct hinic3_rxq`, `struct hinic3_dyna_rxq_res`.
- **Dependencies/integration:** Shared by RX datapath and RX resource setup. `irq_cfg`, `dim`, and page-pool fields show linkage to interrupt moderation and recycling subsystems.
- **Risks/study notes:** CQE layout is hardware-facing and fixed-width; field masks must match firmware exactly.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_tx.c`
- **Purpose:** TX queue allocation, skb DMA mapping, offload encoding, SQ WQE construction, transmit doorbells, completion polling, and flush-on-stop.
- **Important symbols/config:** `hinic3_tx_map_skb()`, `hinic3_tx_offload()`, `hinic3_tso()`, `hinic3_set_wqe_combo()`, `hinic3_prepare_sq_ctrl()`, `hinic3_send_one_skb()`, `hinic3_tx_poll()`.
- **Dependencies/integration:** Uses `hinic3_wq` allocation/accessors, SQ descriptor/task formats from `hinic3_tx.h`, CI read helpers from `hinic3_nic_io.h`, and Linux skb offload metadata. Completion path uses hardware CI written into the coherent CI table.
- **Risks/study notes:** Rollback on DMA-map failure manually restores `prod_idx` and `owner`; that path is correctness-critical. Only VXLAN UDP tunnel checksum offload is recognized; unsupported encapsulation falls back to software checksum. Queue-stop thresholds are adaptive and depend on accurate WQEBB accounting.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_tx.h`
- **Purpose:** TX descriptor/task ABI plus software TX queue metadata.
- **Important symbols/config:** Offload enums, SQ control/task bitfield macros, `struct hinic3_sq_wqe_desc`, `struct hinic3_sq_task`, `struct hinic3_sq_wqe_combo`, `struct hinic3_tx_info`, `struct hinic3_txq`.
- **Dependencies/integration:** Consumed directly by `hinic3_tx.c`; layout drives hardware descriptor writes.
- **Risks/study notes:** `HINIC3_COMPACT_WQEE_SKB_MAX_LEN` and `SQ_CTRL_MAX_PLDOFF` enforce hardware limits; callers must reject oversized compact/offload cases before ringing the doorbell.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_wq.c`
- **Purpose:** Core work-queue allocator and CLA mapping implementation.
- **Important symbols/config:** `hinic3_wq_create()`, `hinic3_wq_destroy()`, `hinic3_wq_reset()`, `hinic3_wq_get_multi_wqebbs()`, `hinic3_wq_is_0_level_cla()`. Supports direct single-page mapping or one-level indirect page-table mapping.
- **Dependencies/integration:** Builds on queue-page helpers and exports WQ storage used by SQ/RQ creation in NIC I/O code.
- **Risks/study notes:** `wq_block_vaddr` stores DMA page addresses in big-endian (`cpu_to_be64`), an ABI detail worth checking against firmware docs. Depth and element size must be powers of two.

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_wq.h`
- **Purpose:** Public WQ structure and inline operations.
- **Important symbols/config:** `struct hinic3_wq`, `struct hinic3_sq_bufdesc`, `hinic3_wq_free_wqebbs()`, `hinic3_wq_get_one_wqebb()`, `hinic3_wq_put_wqebbs()`, `hinic3_wq_get_first_wqe_page_addr()`.
- **Dependencies/integration:** Used by NIC I/O, TX, RX, and command-queue related code.
- **Risks/study notes:** Producer/consumer indices are 16-bit unmasked counters; wrap behavior is intentional, so arithmetic assumes queue depths never exceed that accounting model’s limits.

## `sources/bpf-next/drivers/net/ethernet/i825xx/82596.c`
- **Purpose:** Legacy monolithic i82596 Ethernet driver for m68k VME boards, with explicit big-endian pointer word-swapping and hand-built command/RX rings.
- **Important symbols/config:** `WSWAP*` macros, `struct i596_private`, `init_i596_mem()`, `i596_rx()`, `i596_add_cmd()`, `i596_interrupt()`, module params `i596_debug`, `rx_copybreak`, `ticks_limit`, `max_cmd_backlog`.
- **Dependencies/integration:** Tied to MVME16x/BVME6000 platform conditionals, `virt_to_bus`, cache maintenance, and raw IRQ handling. Registers a single `net_device`.
- **Risks/study notes:** Heavy architecture assumptions are enforced with `#error` outside `__mc68000__`. Uses obsolete DMA/cache patterns and custom linked-list ABIs; debugging requires tracing both CPU-view and chip-view pointers.

## `sources/bpf-next/drivers/net/ethernet/i825xx/Kconfig`
- **Purpose:** Build-time selection for Intel 82586/82593/82596 family drivers.
- **Important symbols/config:** `NET_VENDOR_I825XX` umbrella plus per-platform configs `ARM_ETHER1`, `BVME6000_NET`, `LASI_82596`, `MVME16x_NET`, `SNI_82596`, `SUN3_82586`.
- **Dependencies/integration:** Drives which source files in the local `Makefile` get built.
- **Risks/study notes:** Targets are architecture-specific and mostly legacy; several are `tristate`, but the umbrella entry is only a menu gate.

## `sources/bpf-next/drivers/net/ethernet/i825xx/Makefile`
- **Purpose:** Object mapping for the i825xx driver family.
- **Important symbols/config:** `82596.o` is reused for both `CONFIG_MVME16x_NET` and `CONFIG_BVME6000_NET`; other platforms get dedicated objects.
- **Dependencies/integration:** Mirrors `Kconfig` selections and reveals code-sharing boundaries.
- **Risks/study notes:** Shared `82596.o` implies architecture handling is inside the file rather than split by wrapper modules.

## `sources/bpf-next/drivers/net/ethernet/i825xx/ether1.c`
- **Purpose:** Acorn Ether1 i82586 driver using the card’s onboard RAM as command/data memory, with page-windowed RAM access and ARM-specific buffer copy assembly.
- **Important symbols/config:** RAM layout constants (`TX_AREA_*`, `RX_AREA_*`), `ether1_writebuffer()/readbuffer()`, RAM self-test, `ether1_init_for_open()`, TX allocator `ether1_txalloc()`, IRQ handler, command/RX descriptor setup in card RAM.
- **Dependencies/integration:** Uses `ether1.h` wire-format structs/macros, Acorn expansion-card APIs, direct MMIO windowing, and `net_device` ops.
- **Risks/study notes:** Card RAM layout is manually packed and fragile. `ether1_setmulticastlist()` is a stub, so multicast filtering support is effectively absent in visible code. TX ring logic depends on chained NOP/TX commands stored in device RAM.

## `sources/bpf-next/drivers/net/ethernet/i825xx/ether1.h`
- **Purpose:** Ether1-specific register definitions and i82586 on-card structure layouts.
- **Important symbols/config:** `struct ether1_priv`, register offsets, `scp_t`/`iscp_t`/`scb_t`, command/RFD/RBD/TBD structs, bit definitions for status and config bytes.
- **Dependencies/integration:** Included by `ether1.c` with `__ETHER1_C` to expose private helpers/macros.
- **Risks/study notes:** This is both hardware ABI description and driver-private interface; offsets and field widths are fixed by device RAM format.

## `sources/bpf-next/drivers/net/ethernet/i825xx/lasi_82596.c`
- **Purpose:** HP PA-RISC LASI wrapper around the shared `lib82596.c` implementation.
- **Important symbols/config:** `ca()`, `mpu_port()`, `SYSBUS`, `OPT_SWAP_PORT`, `lan_init_chip()`, parisc device table.
- **Dependencies/integration:** Supplies platform-specific register semantics, MAC retrieval, and noncoherent DMA allocation, then includes `lib82596.c` directly for core logic reuse.
- **Risks/study notes:** Wrapper/source-inclusion pattern means local macros (`SWAP16/32`, `NONCOHERENT_DMA`) materially change library behavior; reading the wrapper and `lib82596.c` together is required.

## `sources/bpf-next/drivers/net/ethernet/i825xx/lib82596.c`
- **Purpose:** Shared i82596 core for platforms that can parameterize endian/MMIO/DMA behavior via macros and wrapper-provided functions.
- **Important symbols/config:** `struct i596_dma` packed shared-memory arena, `virt_to_dma()`, `dma_sync_dev/cpu()`, `init_i596_mem()`, `i596_rx()`, `i596_add_cmd()`, `i596_interrupt()`, `i82596_probe()`.
- **Dependencies/integration:** Intended for textual inclusion by platform wrappers (`lasi_82596.c`, `sni_82596.c`). Depends on wrapper-defined `SWAP16/32`, `ca()`, `mpu_port()`, `SYSBUS`, and optional `NONCOHERENT_DMA`.
- **Risks/study notes:** This is not a standalone compilation unit. Cacheline alignment and DMA-sync rules are central; multiple `BUILD_BUG_ON`s enforce structure sizing. Some remove paths in wrappers free `sizeof(struct i596_private)` instead of `sizeof(struct i596_dma)`, worth double-checking against allocation size.

## `sources/bpf-next/drivers/net/ethernet/i825xx/sni_82596.c`
- **Purpose:** SNI RM platform wrapper for the shared i82596 library.
- **Important symbols/config:** `SWAP32`/`SWAP16` set chip endianness expectations, `OPT_MPU_16BIT`, `ca()`, `mpu_port()`, `sni_82596_probe()`.
- **Dependencies/integration:** Maps MPU/CA/idprom resources from a platform device, allocates coherent DMA backing for `lib82596.c`, and registers through the included library logic.
- **Risks/study notes:** Resource usage is unusual: `platform_get_resource(dev, 0, 0)` for `options` relies on flags bits, not ordinary named resources. Like the LASI wrapper, behavior is split across this file and `lib82596.c`.

## `sources/bpf-next/drivers/net/ethernet/i825xx/sun3_82586.c`
- **Purpose:** Sun3 on-board i82586 driver with DVMA-backed shared memory, hand-built descriptor rings, and direct command-unit/receive-unit control.
- **Important symbols/config:** `sun3_attn586()/reset586()`, memory sizing constants, `struct priv`, `alloc586()`, `init586()`, `alloc_rfa()`, RX/TX interrupt handlers, compile-time choices like `NUM_XMIT_BUFFS`, `NO_NOPCOMMANDS`, `automatic_resume`.
- **Dependencies/integration:** Uses Sun3-specific MMIO, DVMA, PROM MAC address retrieval, and a separate header (`sun3_82586.h`, not shown) for structure definitions.
- **Risks/study notes:** Much logic is compile-time tuned and fragile. The code openly warns about stability differences when `NUM_XMIT_BUFFS` changes. Since required wire-format structs live in an unseen header, descriptor-field interpretation here is only partial from the prompt.
