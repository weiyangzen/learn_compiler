# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h/chunk-080da3996fec-00001-of-00002_research.md` |
| 2 | 262144-303071 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h/chunk-080da3996fec-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-080da3996fec-00001-of-00002`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h`

Partial view of an auto-generated Gaudi ASIC register-map header. Its job is to publish fixed MMIO layout constants for hardware blocks, using preprocessor macros rather than enums/structs. The include guard is `GAUDI_BLOCKS_H_`, and the banner explicitly says not to edit it manually.

Important symbols follow a strict triplet pattern:
- `mm<NAME>_BASE`: 64-bit base address (`...ull`) for a hardware block or sub-block.
- `<NAME>_MAX_OFFSET`: largest register offset visible for that block.
- `<NAME>_SECTION`: reserved span/stride for the block in the overall map, often larger than `MAX_OFFSET`.

Visible block families include:
- Compute/accelerator blocks: `MME0`..`MME3` with `ACC`, `SBAB`, `PRTN`, `CTRL`, `QM`, plus many nested `ARCH_*`, `SHADOW_*`, descriptor, tensor, and AGU subregions.
- SRAM fabric blocks: `SRAM_Y*_*_BANK`, `RTR`, and later debug `FUNNEL` regions.
- Interconnect and DMA-side infrastructure: `SIF_*`, `NIF_*`, `DMA_IF_*`, `SYNC_MNGR_*`, `DMA0`..`DMA7`, `HBM0`..`HBM3`.
- Host/control-side units: `GIC`, `PCIE_*`, `MMU_*`, `CPU_*`, `PSOC_*`.
- NIC datapath blocks: `NIC0`..`NIC4` MAC/PHY/QM/QPC/RX/TX/PM/TS regions plus debug/trace regions.
- TPC blocks: `TPC0`..`TPC7` main config/QM blocks, then extended `EML` debug/config subtrees with `KERNEL_TENSOR_*`, `QM_TENSOR_*`, sync objects, funnels, bus monitors, and ROM tables.
- Trace/debug instrumentation blocks throughout: `ROM_TABLE`, `STM`, `CTI`, `ETF`, `SPMU`, `BMON`, `FUNNEL`, `ETR`.

Dependencies and integration role:
- This header is effectively a data source for low-level driver code that computes MMIO addresses as `BASE + register_offset`.
- It likely pairs with other generated per-register headers for individual register offsets/bitfields; this chunk only exposes block-level placement, not register definitions.
- The repeated templates across MME/TPC/NIC/DMA/debug domains show it is intended for machine-generated consistency across the driver stack and tooling.

Risks visible in this chunk:
- `SECTION` is not interchangeable with `MAX_OFFSET`; code that assumes section size equals used register span will be wrong.
- Repetition is high, so hand-authored consumers are error-prone if they hardcode names instead of using structured tables.
- Ordering is not always intuitive; consumers should not infer layout by monotonic symbol order alone.
- There are naming irregularities that look generator-derived, e.g. `mmMME2_MME2_ACC_ETF_BASE`, so string-based tooling should not assume perfectly regular identifiers.
- Some replicated blocks do not share identical section sizes, so “base + instance * stride” shortcuts may break.

Study notes:
- Treat this as the authoritative block-address catalog for Gaudi MMIO space, not as behavioral documentation.
- The main reading pattern is: locate block family, use `mm..._BASE`, then combine with register offsets from companion headers.
- The map is highly hierarchical: top-level engines, per-engine functional subblocks, then debug/trace overlays for the same engines.
- Since this is only chunk `00001-of-00002`, any conclusions should be limited to the first half of the register map.

### Chunk 2: `chunk-080da3996fec-00002-of-00002`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h`

This chunk is a macro-only hardware address map for Gaudi accelerator blocks, specifically the later tensor processor clusters (`TPC3` through `TPC7`). It defines base MMIO addresses plus paired `*_MAX_OFFSET` and `*_SECTION` constants for per-block register regions, so driver code can target the correct ASIC sub-block without embedding raw addresses.

Important symbols/configuration visible here are the repeated families for each TPC: low-level debug/trace blocks like `ROM_TABLE`, `SPMU`, `ETF`, `STM`, `CTI`, `FUNNEL`, `BUSMON_[0-3]`, then functional blocks such as `*_CFG`, `*_TPC_CFG`, `KERNEL_TENSOR_[0-15]_*`, `KERNEL_SYNC_OBJECT_*`, `QM_TENSOR_[0-15]_*`, `QM_SYNC_OBJECT_*`, `*_TPC_QM_BASE`, and `*_CS_BASE`. The naming encodes hierarchy: `mm<block>_BASE` is the absolute base, while `KERNEL_*` and `QM_*` distinguish kernel-facing tensor config from queue-manager-facing tensor config. The `TPCx_EML_TPC_CFG_MAX_OFFSET`/`SECTION` values show the expected span of each region and are likely consumed by address-validation or block iteration logic elsewhere.

Dependencies are entirely preprocessor-based in this view: downstream C code must include this header and combine these constants with register-offset definitions from other headers to perform MMIO reads/writes. Integration-wise, this file is part of ABI/binary-tooling-relevant hardware description for the habanalabs driver: if these addresses are wrong, firmware-driver interaction, queue management, tensor programming, tracing, or sync-object handling for a specific TPC instance will fail.

Risks in this chunk are mostly maintenance and correctness risks. The file is highly repetitive and hand-audit is difficult; a single incorrect hex base or mismatched `SECTION`/`MAX_OFFSET` would silently misroute accesses. The dense naming also makes copy/paste errors plausible across TPC instances. Another study limitation is that this chunk exposes block boundaries but not per-register semantics, so meaningful behavior analysis depends on companion headers that define offsets inside each region.

Study notes: read this as a topology table, not executable logic. The visible pattern is consistent across `TPC3` to `TPC7`, suggesting a replicated per-core hardware layout with fixed address strides. When tracing driver code, use the macro prefix to locate the layer involved: `KERNEL_*` for kernel tensor state, `QM_*` for queue-manager state, `BUSMON`/`SPMU`/`ETF`/`STM` for observability, and `CS` for control/status space.
