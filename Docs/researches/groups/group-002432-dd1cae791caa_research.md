## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/vsc8211.c`
- Implements Chelsio CXGB3 support for the Vitesse `VSC8211` PHY via `struct cphy_ops`. The file covers reset, interrupt enable/clear/dispatch, autoneg control, power-down, and link-status decoding for both copper and fiber modes.
- Key symbols are the VSC8211 register IDs and interrupt masks, `vsc8211_get_link_status()` vs. `vsc8211_get_link_status_fiber()`, and `t3_vsc8211_phy_prep()`, which probes `VSC8211_EXT_CTRL` to switch from default copper ops to `vsc8211_fiber_ops`, programs Clause 37 view, and reconfigures signal-detect/LED registers.
- Dependencies are all through `common.h` and CXGB3 MDIO helpers like `t3_mdio_read/write/change_bits`, `t3_phy_reset`, `cphy_init`, and generic MII constants. Risks/study notes: link status relies on latch-low `BMSR_LSTATUS` re-read semantics; fiber/copper mode switching uses magic register writes; the `#ifdef UNUSED` automdi path is dead code and not integrated into active ops.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/xgmac.c`
- Provides CXGB3 MAC/XGMAC control: XAUI SERDES reset, PCS reset, MAC reset, address filtering, RX mode, MTU/FIFO tuning, speed/duplex/flow-control programming, enable/disable, watchdog recovery, and RMON stats accumulation.
- Important symbols are `t3_mac_reset()`, `t3b2_mac_reset()`, `t3_mac_set_rx_mode()`, `t3_mac_set_mtu()`, `t3_mac_enable()/disable()`, `t3b2_mac_watchdog_task()`, and `t3_mac_update_stats()`. Address filtering splits between 8 exact-match slots and a 64-bit multicast hash derived by `hash_hw_addr()`.
- Dependencies are low-level register helpers from `common.h`/`regs.h`, Linux `net_device` multicast iteration, and adapter revision helpers like `uses_xaui()`/`is_10G()`. Risks/study notes: behavior is heavily silicon-revision-specific, live MTU changes drain RX FIFO and temporarily alter RX config, and watchdog/reset paths use hardware sequencing and timing delays that are hard to reason about without hardware docs.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/Makefile`
- Kbuild manifest for the `cxgb4` driver. It builds `cxgb4.o` when `CONFIG_CHELSIO_T4` is enabled and lists the object composition for the core driver plus optional feature modules.
- Important configuration switches are `CONFIG_CHELSIO_T4_DCB`, `CONFIG_CHELSIO_T4_FCOE`, `CONFIG_DEBUG_FS`, and `CONFIG_THERMAL`, which append feature-specific objects.
- Integration role: this is the build-time map for the CXGB4 driver subset, including debug/dump pieces like `cudbg_common.o`, `cudbg_lib.o`, and `cudbg_zlib.o`. Study note: this file is the quickest way to see which source units are compiled into the final driver image.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.c`
- Manages the CLIP table used for address-based offload bookkeeping, especially IPv6 local addresses tied to a physical device. It hashes entries into a software table and issues firmware mailbox commands for IPv6 CLIP allocation/release.
- Core symbols are `cxgb4_clip_get()`, `cxgb4_clip_release()`, `cxgb4_update_root_dev_clip()`, `clip_tbl_show()`, and `t4_init_clip_tbl()/t4_cleanup_clip_tbl()`. Hashing splits the table into IPv4 and IPv6 halves via `ipv4_clip_hash()` and `ipv6_clip_hash()`.
- Dependencies include `netdev2adap()`, `t4_wr_mbox_meat()`, IPv6 address lists via `inet6_dev`, VLAN/master-device traversal, and the `clip_tbl`/`clip_entry` definitions. Risks/study notes: `cxgb4_clip_get()` does not re-check for duplicates after dropping the read lock, and the IPv6 FW-allocation failure path leaves the newly allocated entry linked into the hash/free accounting state before returning an error.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.h`
- Declares the CLIP table data model: `struct clip_entry` stores a refcounted IPv4/IPv6 sockaddr plus list linkage and a per-entry spinlock; `struct clip_tbl` owns the free list, hash buckets, counters, and lock.
- Important symbols are the flexible-array `hash_list[]`, `CLIPT_MIN_HASH_BUCKETS`, and the public API prototypes for init, get/release, root-device refresh, debugfs/seqfile display, and cleanup.
- Integration role: shared contract between the CLIP implementation and the wider driver via `adapter->clipt` in `cxgb4.h`. Study note: the table uses a global RW lock plus per-entry spinlock, so callers need to understand both layers when reviewing lifetime/concurrency.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_common.c`
- Supplies buffer-management helpers used by all CUDBG collectors. It abstracts whether collectors write directly into the output buffer or into a reusable compression staging buffer.
- `cudbg_get_buff()` validates space, switches to `compress_buff` when compression is enabled, and fills a `struct cudbg_buffer`; `cudbg_put_buff()` clears the compression buffer and resets the view; `cudbg_update_buff()` advances the final output offset.
- Dependencies are the CUDBG init/buffer types from `cudbg_if.h` and `cudbg_lib_common.h`. Risk/study note: uncompressed collectors rely on a later `cudbg_update_buff()` call to commit space usage, so misuse of the helper sequence would silently corrupt offsets.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_entity.h`
- Defines the on-dump payload schemas for CUDBG entities: mailbox logs, CIM queue config, PM stats, indirect-register buffers, memory layout info, TCAM dumps, queue-descriptor dumps, VPD data, and multiple versioned records.
- Important symbols include `CUDBG_ENTITY_SIGNATURE`, `cudbg_region[]`, `struct cudbg_meminfo`, `struct cudbg_tid_info_region_rev1`, `struct cudbg_mps_tcam`, `struct cudbg_ulptx_la`, `struct cudbg_qdesc_entry/info`, and the `enum cudbg_qdesc_qtype`.
- Integration role: this is the dump ABI between collectors and dump consumers. Risks/study notes: many structures depend on external hardware macros and exact field layout; flexible-array payloads and version headers must stay synchronized with readers, or dumps become unreadable.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_if.h`
- Public CUDBG interface header defining error/status codes, debug-entity IDs, and the `struct cudbg_init` execution context passed into collectors.
- Key items are `CUDBG_MAJOR_VERSION`/`CUDBG_MINOR_VERSION`, `enum cudbg_dbg_entity_type`, the compression/workspace fields in `cudbg_init`, and `cudbg_mbytes_to_bytes()`.
- Integration role: stable front door for collector dispatch and dump header versioning. Study note: entity IDs here are used as indexes into entity-header tables elsewhere, so enum stability matters.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib.c`
- Main CUDBG implementation file. It contains entity sizing (`cudbg_get_entity_length()`), buffer/compression plumbing, firmware-attached vs. backdoor read policy, memory-region discovery, and most `cudbg_collect_*` routines for hardware, firmware, memory, queue, TCAM, and flash dump content.
- Important symbols include the chip-specific indirect-register descriptor tables; `cudbg_fill_meminfo()`, `cudbg_memory_read()`, `cudbg_read_fw_mem()`, `cudbg_collect_dump_context()`, `cudbg_collect_mps_tcam()`, `cudbg_collect_le_tcam()`, `cudbg_collect_qdesc()`, and helper classifiers like `cudbg_fill_le_tcam_info()` and `cudbg_fill_qdesc_num_and_size()`.
- Dependencies are extensive: `cxgb4.h`, `t4_regs.h`, mailbox/PCI/VPD/memory-window helpers, queue structures, ULD state, and zlib wrappers. Risks/study notes: the file is highly hardware-revision-dependent and uses many fallback paths; some collectors intentionally degrade to partial data; `cudbg_collect_qdesc()` caps staging memory to `CUDBG_DUMP_BUFF_SIZE`, so very large live queue state can truncate collection without a strong per-queue error signal.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib.h`
- Declares the CUDBG collector entry points and utility helpers, and provides inline mappings from ULD type to queue-descriptor dump type plus inline serializers for TXQ/RXQ/FLQ descriptors.
- Important APIs are all `cudbg_collect_*` functions, `cudbg_get_entity_length()`, `cudbg_fill_meminfo()`, `cudbg_fill_le_tcam_info()`, `cudbg_fill_qdesc_num_and_size()`, and `cudbg_next_qdesc()`.
- Integration role: internal library surface shared by the CUDBG dispatcher and collectors. Risk/study note: the inline qdesc fillers memcpy live ring memory based on queue size fields, so correctness depends entirely on callers having precomputed enough buffer space and holding the right external synchronization.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib_common.h`
- Defines common CUDBG dump-format headers and helper structs: the top-level `cudbg_hdr`, per-entity `cudbg_entity_hdr`, version header, transient buffer view, and error reporting record.
- Important constants are `CUDBG_SIGNATURE`, compression type enums, `CDUMP_MAX_COMP_BUF_SIZE`, and `CUDBG_CHUNK_SIZE`, which set the chunking policy for large reads and compressed writes.
- Integration role: shared metadata/ABI used by the dispatcher, collectors, and compression layer. Risks/study notes: `struct cudbg_hdr` uses bitfields for `dump_type` and `compress_type`, which is compact but makes binary layout/compiler assumptions part of the dump format.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_zlib.c`
- Implements zlib-based compression for CUDBG chunks. Each compressed chunk gets a prepended `struct cudbg_compress_hdr`, then the input buffer is deflated into the output buffer using the workspace supplied in `cudbg_init`.
- Key symbols are `cudbg_get_compress_hdr()` and `cudbg_compress_buff()`, which call `zlib_deflateInit2()`, `zlib_deflate()`, and `zlib_deflateEnd()` with fixed CUDBG tuning constants.
- Dependencies are Linux zlib plus the CUDBG buffer/init types. Risk/study note: on some early error returns after `deflateInit2()`, the function exits without `zlib_deflateEnd()`, and it assumes the remaining output window is sufficient for both header and compressed payload.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_zlib.h`
- Declares the CUDBG compression header format and zlib tuning constants used by the CUDBG dump path.
- Important symbols are `CUDBG_ZLIB_COMPRESS_ID`, `CUDBG_ZLIB_WIN_BITS`, `CUDBG_ZLIB_MEM_LVL`, `struct cudbg_compress_hdr`, and `cudbg_get_workspace_size()`.
- Integration role: tiny adapter between CUDBG logic and Linux zlib. Study note: the compression header reserves substantial space (`rsvd[32]`), signaling an intentionally extensible on-dump chunk format.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4.h`
- Central internal header for the CXGB4 driver. It defines core adapter state, port/link structures, queue/ring structures, filter specifications, firmware/mailbox helpers, register accessors, constants, and function prototypes spanning most driver subsystems.
- Critical symbols are `struct adapter`, `struct adapter_params`, `struct port_info`, `struct sge` and its queue types, `struct link_config`, `struct filter_entry`, the `MEM_*` and queue sizing enums, inline accessors like `t4_read_reg()`/`t4_write_reg()`, and adapter/netdev conversion helpers.
- Integration role: this is the main dependency hub for the entire CXGB4 source tree, including CLIP and CUDBG. Risks/study notes: the header is very broad and tightly coupled; many structs are effectively cross-module ABI; understanding `adapter->params`, `adapter->sge`, `adapter->tids`, and mailbox helpers is the best entry point for studying surrounding files.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.c`
- Top-level CUDBG dispatcher for ethtool and vmcore dumps. It groups entities into HW, memory, and flash sets, computes expected dump size, initializes the CUDBG header, optionally enables zlib compression, and iterates entities while recording per-entity metadata and errors.
- Important symbols are the `cxgb4_collect_*_dump[]` tables, `cxgb4_get_dump_length()`, `cxgb4_cudbg_collect()`, `cxgb4_cudbg_collect_entity()`, `cxgb4_init_ethtool_dump()`, and `cxgb4_cudbg_vmcore_add_dump()`.
- Dependencies are the CUDBG library and the driver’s `adapter`/`vmcoredd` integration. Risks/study notes: `CXGB4_ETH_DUMP_ALL` intentionally excludes flash; entity headers are located by enum ID via `cudbg_get_entity_hdr()`, so `CUDBG_MAX_ENTITY` and enum numbering must remain aligned.

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_cudbg.h`
- Public CXGB4-facing CUDBG header defining dump buffer sizing, entity callback type, dump grouping flags, and the exported collection APIs.
- Key symbols are `CUDBG_DUMP_BUFF_SIZE`, `CUDBG_COMPRESS_BUFF_SIZE`, `struct cxgb4_collect_entity`, `enum CXGB4_ETHTOOL_DUMP_FLAGS`, and `CXGB4_ETH_DUMP_ALL`.
- Integration role: bridge between the generic CUDBG library and CXGB4 ethtool/vmcore plumbing. Study note: `CXGB4_ETH_DUMP_ALL` covers HW and memory only, so callers must request flash explicitly if they want serial-flash contents.
