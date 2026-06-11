# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvneta_bm.c

Source group: `group-002528-a6e8a8719d90`
Grouped report: `Docs/researches/groups/group-002528-a6e8a8719d90_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvneta_bm.c`
- Purpose: platform driver for the Marvell NETA Buffer Manager (BM). It owns BM register programming, internal SRAM/BPPI allocation, per-pool lifecycle, and exported helpers used by the NETA Ethernet driver.
- Important symbols: `mvneta_bm_probe/remove()` bind the device, enable the clock, map registers, allocate SRAM via `of_gen_pool_get()`/`gen_pool_dma_alloc()`, initialize pools, and tear everything down. `mvneta_bm_pool_use()`, `mvneta_bm_bufs_free()`, `mvneta_bm_pool_destroy()`, and `mvneta_bm_construct()` are the main exported integration points.
- Pool setup flow: `mvneta_bm_pools_init()` starts the BM unit, resets pool read/write pointers, reads DT properties like `pool%d,capacity` and `pool%d,pkt-size`, clamps/alines capacities, and programs `MVNETA_BM_POOL_SIZE_REG`. `mvneta_bm_pool_create()` allocates coherent BPPE storage, resolves MBUS target/attr, writes pool base, programs crossbar targeting, and enables the pool.
- Dependencies: Linux DMA API, `hwbm_pool` allocator framework, DT/OF, genalloc SRAM pools, MBUS window lookup (`mvebu_mbus_get_dram_win_info`), platform/clock subsystems, and register definitions from `mvneta_bm.h`.
- Integration role: this file is the BM-side resource manager that other Marvell NETA code can obtain through `mvneta_bm_get()` and then use to back RX buffer recycling/refill.
- Risks: `*(u32 *)buf = (u32)buf` and `(u32)bm_pool->virt_addr` truncate pointers on 64-bit builds; `phys_to_virt(buf_phys_addr)` assumes a direct mapping for DMA addresses; partial failure after `hwbm_pool_add()` leaves a created pool with underfilled buffers; `dn->data = priv` is legacy-style node data coupling.
- Study notes: track the two address spaces separately: BM register block (`reg_base`) and BPPI SRAM window (`bppi_virt_addr`). The BM hardware contract is unusual: the first 4 bytes of each RX buffer must contain its virtual address for later descriptor cookie handling.
