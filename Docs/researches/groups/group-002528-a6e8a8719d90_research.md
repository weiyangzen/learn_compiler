## `sources/bpf-next/drivers/net/ethernet/marvell/mvneta_bm.c`
- Purpose: platform driver for the Marvell NETA Buffer Manager (BM). It owns BM register programming, internal SRAM/BPPI allocation, per-pool lifecycle, and exported helpers used by the NETA Ethernet driver.
- Important symbols: `mvneta_bm_probe/remove()` bind the device, enable the clock, map registers, allocate SRAM via `of_gen_pool_get()`/`gen_pool_dma_alloc()`, initialize pools, and tear everything down. `mvneta_bm_pool_use()`, `mvneta_bm_bufs_free()`, `mvneta_bm_pool_destroy()`, and `mvneta_bm_construct()` are the main exported integration points.
- Pool setup flow: `mvneta_bm_pools_init()` starts the BM unit, resets pool read/write pointers, reads DT properties like `pool%d,capacity` and `pool%d,pkt-size`, clamps/alines capacities, and programs `MVNETA_BM_POOL_SIZE_REG`. `mvneta_bm_pool_create()` allocates coherent BPPE storage, resolves MBUS target/attr, writes pool base, programs crossbar targeting, and enables the pool.
- Dependencies: Linux DMA API, `hwbm_pool` allocator framework, DT/OF, genalloc SRAM pools, MBUS window lookup (`mvebu_mbus_get_dram_win_info`), platform/clock subsystems, and register definitions from `mvneta_bm.h`.
- Integration role: this file is the BM-side resource manager that other Marvell NETA code can obtain through `mvneta_bm_get()` and then use to back RX buffer recycling/refill.
- Risks: `*(u32 *)buf = (u32)buf` and `(u32)bm_pool->virt_addr` truncate pointers on 64-bit builds; `phys_to_virt(buf_phys_addr)` assumes a direct mapping for DMA addresses; partial failure after `hwbm_pool_add()` leaves a created pool with underfilled buffers; `dn->data = priv` is legacy-style node data coupling.
- Study notes: track the two address spaces separately: BM register block (`reg_base`) and BPPI SRAM window (`bppi_virt_addr`). The BM hardware contract is unusual: the first 4 bytes of each RX buffer must contain its virtual address for later descriptor cookie handling.

## `sources/bpf-next/drivers/net/ethernet/marvell/mvneta_bm.h`
- Purpose: register map, bitfields, pool sizing constants, core BM structs, and the public API/stub layer for `CONFIG_MVNETA_BM`.
- Important symbols: `struct mvneta_bm` holds mapped regs, clock, platform device, BPPI SRAM info, and pool array; `struct mvneta_bm_pool` wraps `struct hwbm_pool` with BM-specific state like `type`, `pkt_size`, `buf_size`, DMA-visible BPPE storage, and `port_map`.
- Hardware interface: macros define BM config/command/XBAR/pool/intr registers and packet/buffer sizing helpers such as `MVNETA_RX_BUF_SIZE(pkt_size)`. Inline `mvneta_bm_pool_put_bp()`/`get_bp()` perform relaxed MMIO accesses into the BPPI SRAM aperture.
- Configuration role: the `#if IS_ENABLED(CONFIG_MVNETA_BM)` split lets client drivers compile against the same API with no-op fallbacks when BM support is disabled.
- Risks: several APIs expose `u32` buffer pointer semantics (`mvneta_bm_pool_get_bp()` returns `u32`), which matches the implementation’s 32-bit cookie model and is a portability constraint. `port_map` is just `u8`, so sharing semantics are limited to 8 ports.
- Study notes: this header is both a hardware spec summary and an ABI contract for peer driver code. Read it alongside `mvneta_bm.c` to map each helper to its register effects.

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/Makefile`
- Purpose: Kbuild aggregation for the Marvell PPv2 driver.
- Important symbols/configuration: `obj-$(CONFIG_MVPP2) := mvpp2.o` builds a composite object. `mvpp2-y` always includes `mvpp2_main.o`, `mvpp2_prs.o`, `mvpp2_cls.o`, `mvpp2_debugfs.o`; `mvpp2_tai.o` is added only under `CONFIG_MVPP2_PTP`.
- Integration role: shows classifier and debugfs support are not optional subfeatures once `CONFIG_MVPP2` is enabled, while PTP/TAI support is.
- Risks: none in logic, but it is the build-time proof that the interfaces in `mvpp2.h`, `mvpp2_cls.h`, and debugfs/PTP code are expected to link into one driver object.
- Study notes: useful for scoping the PPv2 subsystem into main datapath, parser, classifier/RSS, debugfs observability, and optional timestamping.

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2.h`
- Purpose: master hardware/driver header for PPv2. It contains register definitions, sizing constants, descriptor layouts, driver-wide structs, and cross-file function prototypes.
- Important symbols: `struct mvpp2` is the shared device context; `struct mvpp2_port` is the per-netdev state; `struct mvpp2_rx_queue`, `struct mvpp2_tx_queue`, and `struct mvpp2_bm_pool` model DMA rings and BM pools; `struct mvpp21_*`/`mvpp22_*` descriptor structs capture the hardware ABI for PPv2.1 vs PPv2.2/2.3.
- Configuration/hardware split: macros distinguish PPv2 generations (`MVPP21`, `MVPP22`, `MVPP23`), register regions (parser, classifier, BM, TX scheduler, GMAC/XLG/XPCS/PTP), and optional PTP hooks under `CONFIG_MVPP2_PTP`.
- Dependencies: core networking (`net_device`, phylink, XDP, flow offload, page_pool), clocks/regmap, DMA, ethtool-facing classifier/RSS support, and optional timestamping support.
- Integration role: this is the central contract between `mvpp2_main.c`, parser/classifier code, debugfs, and optional PTP code. It also defines many hardware-facing constants that user-visible behavior depends on, such as RX headroom, queue limits, BM pool sizes, and coalescing defaults.
- Risks: header is dense and multi-generational, so a wrong register/mask selection by `hw_version` can silently program the wrong block. The descriptor structs are hardware ABI-critical; any padding/layout mismatch would be fatal.
- Study notes: separate it mentally into domains: datapath descriptors, queue/buffer sizing, BM, parser/classifier, MAC/PCS/PTP, and driver state. The RX/TX descriptor unions are especially important for understanding generation-specific code paths.

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.c`
- Purpose: implements classifier and RSS programming for PPv2, including default flow templates, lookup/flow table accessors, C2 TCAM programming, ethtool RX flow steering, and RSS context management.
- Important symbols: the static `cls_flows[]` table is the core model, enumerating many packet variants (IPv4/IPv6, TCP/UDP, fragmented/non-fragmented, tagged/untagged) with supported HEK hash fields and parser result-info matches. `mvpp2_cls_init()` clears and initializes classifier hardware; `mvpp22_port_rss_init()` creates the default RSS table and default hash policies.
- Flow programming: `mvpp2_cls_flow_read/write()` and `mvpp2_cls_lookup_read/write()` manipulate classifier tables; `mvpp2_cls_c2_read/write()` manipulate the C2 TCAM/action RAM. Helper setters encode HEK fields, engine choice (`C2`, `C3HA`, `C3HB`), port selection, LU type, and priorities.
- Ethtool integration: `mvpp2_ethtool_rxfh_set/get()` map ethtool hash field flags to hardware HEK options; `mvpp2_ethtool_cls_rule_ins/get/del()` translate ethtool flow specs into C2 TCAM rules plus flow-table glue entries, with only queue/drop actions and limited key support.
- RSS context lifecycle: `mvpp22_rss_context_create()`, `mvpp22_port_rss_ctx_create/delete()`, and `*_indir_set/get()` manage up to `MVPP22_N_RSS_TABLES` hardware tables. `mvpp22_rxfh_indir()` derives queue mappings with CPU-awareness.
- Dependencies: `mvpp2.h`, `mvpp2_cls.h`, `mvpp2_prs.h`, ethtool flow APIs, generic flow dissector/action helpers, and the low-level `mvpp2_read/write()` MMIO helpers defined elsewhere.
- Risks: classifier state is heavily encoded by macros and table indices, so off-by-one/index-range mistakes would misroute traffic. RFS support is deliberately narrow: only some dissector keys, only C2, only up to 64 bits of match material, and no combined RSS-context-plus-queue-offset action. `mvpp22_rxfh_indir()` assumes `port->nrxqs / num_possible_cpus()` is meaningful.
- Study notes: read in layers: `cls_flows[]` model first, then table accessor helpers, then initialization (`mvpp2_cls_init`/`mvpp2_cls_port_config`), then RSS config, then ethtool rule insertion/removal. Much of the file is translating Linux flow abstractions into Marvell-specific HEK/C2 encodings.

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_cls.h`
- Purpose: classifier/RSS constants, field IDs, flow ID layouts, indexing macros, C2 action encodings, and prototypes shared by classifier, parser, main driver, and debugfs.
- Important symbols: HEK option bits such as `MVPP22_CLS_HEK_OPT_IP4SA`; engine enum `mvpp2_cls_engine`; `struct mvpp2_cls_c2_entry`, `mvpp2_cls_flow`, `mvpp2_cls_flow_entry`, `mvpp2_cls_lookup_entry`; flow-table index macros like `MVPP2_CLS_FLT_HASH_ENTRY()` and per-port C2 index macros like `MVPP22_CLS_C2_RSS_ENTRY()`.
- Integration role: defines the software view of the classifier hardware. The indexing macros are central: they partition the flow table into per-flow, per-port, RSS, and RFS slices, and they partition the C2 TCAM into per-port ranges plus RSS/default entries.
- Dependencies: includes `mvpp2.h` and `mvpp2_prs.h`, so it bridges parser result-info, classifier flow IDs, and the device/port types.
- Risks: the iteration macros (`for_each_cls_flow_id*`) depend on `cls_flows[]` entries for the same `flow_id` being contiguous; changing table order in the `.c` file without preserving grouping would break logic subtly.
- Study notes: this header is the key to decoding the table arithmetic in `mvpp2_cls.c`. Follow the macros before reading the implementation so the various `index` calculations make sense.

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2_debugfs.c`
- Purpose: debugfs observability for parser entries, classifier C2 entries, classifier flow-table entries, logical flows, and per-port filters/hash-engine state.
- Important symbols: `struct mvpp2_dbgfs_entries` preallocates all debugfs backing objects. Show handlers such as `mvpp2_dbgfs_prs_*`, `mvpp2_dbgfs_flow_*`, and `mvpp2_dbgfs_flow_c2_*` expose live hardware-derived information via seq_file.
- Exposed state: parser entry validity/lookup-id/AI/header bytes/SRAM/hits/port-map; C2 hit counters, default RXQ, RSS enable state; flow lookup/flow-table hit counts; per-port hash HEK options and selected classifier engine; MAC and VID parser filters currently active on each port.
- Dependencies: debugfs/seq_file, classifier helpers from `mvpp2_cls.*`, parser helpers from `mvpp2_prs.*`, and `priv->prs_shadow` state maintained elsewhere.
- Integration role: purely diagnostic, but it mirrors the classifier/parser programming model closely enough to be a useful map of how the rest of the subsystem is expected to behave at runtime.
- Risks: debugfs creation paths ignore many allocation failures except via final cleanup; some files are created with mode `0644` even though only show handlers are defined, so writeability is nominal rather than implemented. State is read live from hardware and shadow tables without extra locking in this file.
- Study notes: this file is valuable for reverse-mapping hardware structures into readable concepts. The directory structure it builds also hints at the driver’s internal decomposition: parser, classifier/C2, flow table, per-port filters, and per-flow per-port RSS/hash state.
