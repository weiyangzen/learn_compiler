## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`

This chunk is a pure register-map header for Gaudi2 Linux-driver blocks. It contains no code paths or types, only `#define` constants that encode MMIO base addresses and layout metadata for hardware blocks. The visible slice starts mid-definition, then spans late `DCORE1` blocks and a large `DCORE2` range.

**Purpose**
- Establishes compile-time addresses for ASIC sub-blocks used by driver code to program or inspect hardware.
- Encodes three recurring facts per block/sub-block:
  - `mm..._BASE`: physical/MMIO base address
  - `..._MAX_OFFSET`: largest offset/register span within that window
  - `..._SECTION`: stride/window size used for grouping or repeated layouts

**Important symbol patterns**
- Naming is highly structured: `mmDCORE{n}_{BLOCK...}_BASE`, paired with `{BLOCK...}_MAX_OFFSET` and `{BLOCK...}_SECTION`.
- Visible families include:
  - `DCORE1_SRAM{0..7}` bank/router/debug-counter regions
  - `DCORE1_EDMA{0,1}` QM/core/master-interface blocks
  - `DCORE1_DEC{0,1}` and `VDEC{0,1}` decode/control/master-interface blocks
  - `DCORE2_TPC{0..5}` queue-manager/config/master-interface regions
  - `DCORE2_HMMU{0..3}` MMU/STLB/scrambler/master-interface blocks
  - `DCORE2_MME_*` compute/control/SBTE/writeback blocks
  - `DCORE2_SYNC_MNGR_*`, `HIF{0..3}`, `RTR{0..7}`, `SRAM{0..7}`, and start of `DCORE2_EDMA0`
- TPC config layout is especially dense and ABI-relevant:
  - `CFG_KERNEL_TENSOR_{0..15}`
  - `CFG_QM_TENSOR_{0..15}`
  - `CFG_KERNEL_SYNC_OBJECT`, `CFG_QM_SYNC_OBJECT`
  - `CFG_KERNEL`, `CFG_QM`, `CFG_AXUSER`
- QM blocks expose repeated `QMAN_WR64_BASE_ADDR{0..15}` registers, suggesting indexed writeback/address slots.
- Router blocks expose many per-path stats windows:
  - `HBW/LBW RD_RQ`, `RD_RS`, `WR_RQ`, `WR_RS`
  - `E2E_*_LL_STAT`
  - transaction stats and `MFIFO`

**Dependencies / integration role**
- This header depends only on the C preprocessor; there are no local includes visible in the chunk.
- Integration is through any driver code that needs stable symbolic addresses for MMIO reads/writes, polling, debug counters, queue-manager setup, tensor configuration, or routing statistics.
- These constants are ABI-adjacent: if they change, compiled driver access patterns change immediately.

**Risks / anomalies visible in the chunk**
- The chunk begins mid-token (`_DBG_CNT_BASE ...`), so the first symbol is incomplete in this view.
- Several entries look mechanically generated; any generation bug would replicate widely.
- At least one suspicious inconsistency is visible:
  - `mmDCORE2_TPC{0..5}_CFG_KERNEL_TENSOR_0_BASE` is followed by `DCORE2_TPC{n}_QM_SPECIAL_SECTION 0x1800` instead of a matching `CFG_KERNEL_TENSOR_0_SECTION`.
- Some `SECTION` values are nonuniform even inside similar families (`0x1000`, `0x1800`, `0x3180`, `0x5180`, `0xA180`, `0x23180`), so callers cannot safely assume a fixed stride by block class.
- Because these are raw numeric macros, there is no type safety, bounds enforcement, or duplicate-name protection beyond the preprocessor.

**Study notes**
- Read this file as a hardware memory atlas, not as logic.
- The repeated triplet `BASE/MAX_OFFSET/SECTION` is the core abstraction.
- For reverse-mapping a runtime access, first identify `DCORE`, then block family (`TPC`, `MME`, `RTR`, `SRAM`, `EDMA`, etc.), then sub-window (`QM`, `CFG`, `MSTR_IF`, stats/debug/special).
- `SPECIAL` regions appear almost everywhere and likely collect nonstandard or auxiliary registers; they are worth checking first during low-level debugging.
- Router/SRAM debug-counter and MME/TPC config regions are the most information-dense parts of this slice.
