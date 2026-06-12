# Chunk Research: chunk_089ea478de10_0010

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`  
Line range: 42846-45067

## Scope

This chunk is the final section of the Gaudi2 Linux-driver block-address header. It contains preprocessor constants for memory-mapped hardware debug and trace apertures, then closes the header guard at line 45067. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range starts in the middle of the `DCORE2_VDEC1` coresight/debug block and then covers the remaining generated-style address map:

- Tail of `DCORE2_VDEC1` from `DCORE2_VDEC1_CS_ROM_TBL_SECTION` through its BMON definitions.
- Full `DCORE3` debug/trace map: ROM table, HMMU0-3, MME control/SBTE/ACC blocks, SM, trace funnels, EDMA0-1, VDEC0-1, and XBAR-related entries.
- Global debug/trace blocks around CA53, PCI/PCIE, TOP, PSOC, PDMA0-1, XDMA, CPU, PMMU, ROT0-1, ARC farm, KDMA, and PCIE VDEC blocks.
- HBM0-HBM5 MC0/MC1 coresight blocks.
- NIC0-NIC11 debug blocks from `0x7300000` through `0x75F9000`.

The chunk has 2220 `#define` lines: 740 base-address constants, 740 max-offset constants, and 740 section-size constants. The counts are balanced only because the requested range begins with a `SECTION` define for a block whose `BASE` and `MAX_OFFSET` are in the previous chunk, while the final `NIC11_DBG_FUNNEL_NCH` block has only `BASE` and `MAX_OFFSET` before the file ends.

## APIs And Data Surface

The API surface is entirely macro-based. For each hardware aperture the header generally provides:

- `mm<block>_BASE`: an unsigned long long physical/register base address, using the `ull` suffix.
- `<block>_MAX_OFFSET`: the visible per-block register span, commonly `0x1000` and occasionally larger such as `0x1400` for ARC RTT blocks.
- `<block>_SECTION`: the reservation/alignment span for the block inside the larger address map.

Representative block families visible in this chunk include:

- Coresight component types: `CS_ROM_TBL`, `CS_DBG_ROM_TABLE`, `STM`, `CTI`, `ETF`, `SPMU`, `USER_CTI`, `BMON_CTI`, `BMON`, `ARC_RTT`, and `FUNNEL`.
- DCORE-local units: `DCORE3_HMMU*`, `DCORE3_MME_*`, `DCORE3_SM`, `DCORE3_EDMA*`, `DCORE3_VDEC*`, and `DCORE*_XBAR`.
- System-level units: `PCIE_*`, `PSOC_*`, `PDMA*`, `CPU_*`, `PMMU_*`, `ROT*`, `ARC_FARM_*`, `KDMA_*`, `HBM*_MC*`, and `NIC*_DBG_*`.

The constants are intended to be included by C sources that need fixed register block addresses. They do not create linkable symbols, storage, or runtime initialization.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior appears only through consumers that use these macros to build address tables or security ranges.

The visible consumer pattern is table-driven:

- `gaudi2_coresight.c` maps Gaudi2 coresight IDs to these `mm..._BASE` constants for STM, ETF, funnel, BMON, SPMU, and grouped per-engine debug descriptors.
- HMMU and engine coresight descriptors combine related constants from this chunk, for example `DCORE3_HMMU0` uses `mmDCORE3_HMMU0_CS_*` and `mmDCORE3_HMMU0_BMON_*`; `DCORE3_VDEC1` uses `mmDCORE3_VDEC1_CS_*` and `mmDCORE3_VDEC1_BMON_*`.
- NIC debug descriptors use the repeated two-slice NIC pattern: slice 0 at each NIC's first `0x?00000` aperture, slice 1 at the next `0x?20000` aperture, followed by TX and NCH funnels.
- `gaudi2_security.c` references at least `mmNIC11_DBG_FUNNEL_NCH_BASE + HL_BLOCK_SIZE` when defining low-bandwidth/security ranges, so the end of this chunk affects security aperture boundaries.

Any control-flow decisions about whether a block is enabled, secured, traced, or exposed are outside this header. This chunk supplies the numeric constants those decisions act on.

## State And Invariants

The state represented here is immutable hardware address-map data encoded as C preprocessor definitions.

Important invariants visible in the range:

- Most block definitions are arranged in triples: base, maximum offset, and section size.
- Addresses generally advance on `0x1000`, `0x8000`, `0x10000`, `0x20000`, or larger aperture boundaries depending on block family.
- Many coresight/debug blocks use a common component order: ROM table, STM, CTI, ETF, SPMU, user CTI, BMON CTI, BMON instances, ARC RTT, and funnels.
- HMMU blocks include five BMON instances with the visible declaration order `0`, `1`, `3`, `2`, `4`; consumers in `gaudi2_coresight.c` remap those into logical BMON ID order.
- HBM MC blocks use `USER_CTI_SECTION 0xA000` and large `FUNNEL_SECTION` values, mostly `0x30000`, with `HBM5_MC1_FUNNEL_SECTION 0x20000` at the tail of the HBM range.
- NIC0-NIC11 blocks repeat a 72-define template, but `NIC11_DBG_FUNNEL_NCH_SECTION` is absent because the file ends after `NIC11_DBG_FUNNEL_NCH_MAX_OFFSET`.
- Line 45067 closes `GAUDI2_BLOCKS_LINUX_DRIVER_H_`, so this is the final chunk of the header.

## Dependencies

Direct dependencies are minimal because the file is a standalone macro header. It depends only on the C preprocessor and on consumers using the same naming conventions.

Semantic dependencies are stronger:

- The constants must match the Gaudi2 hardware register map and any generator/source-of-truth used to emit `asic_reg` headers.
- Consumers depend on naming stability. For example, `mmDCORE3_MME_CTRL_STM_BASE`, `mmDCORE3_VDEC1_CS_ETF_BASE`, and `mmNIC11_DBG_FUNNEL_NCH_BASE` are referenced by exact macro name in Gaudi2 driver code.
- The `_MAX_OFFSET` and `_SECTION` values must stay consistent with block-size assumptions such as `HL_BLOCK_SIZE` in security/range code.
- The final header guard close depends on the opening guard and earlier include content outside this chunk.

Observed cross-file consumers include:

- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c`
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_security.c`

## Risks And Edge Cases

- A wrong base address would direct MMIO reads or writes to the wrong hardware block, which can break debug capture, security setup, or device initialization.
- A wrong `_SECTION` can affect range calculations even when `_MAX_OFFSET` is correct, because consumers may reserve or skip by section size rather than by the directly accessible register span.
- The line-range start is not a block boundary: `DCORE2_VDEC1_CS_ROM_TBL_SECTION` belongs to a triple whose `BASE` and `MAX_OFFSET` appear before line 42846.
- The file end is also not a complete triple for `NIC11_DBG_FUNNEL_NCH`; only `BASE` and `MAX_OFFSET` are present in this file. Any consumer expecting every `*_BASE` macro to have a matching `*_SECTION` macro would fail for this specific block.
- Repeated templates invite copy/paste or generator errors: NIC0-NIC11 differ mostly by high address bits, while HBM and DCORE families use similar component sequences with subtle section-size differences.
- Some logical orders differ from declaration order, notably HMMU BMON `3` preceding `2`; table consumers must not assume textual order is always logical numeric order.
- The `ull` suffix matters because addresses exceed small integer ranges and are used as MMIO address constants. Dropping it could change compile-time type behavior on some build configurations.
- Since these are macros, the compiler cannot validate address-map coherence, overlap, section coverage, or correspondence to actual hardware.

## Unresolved Cross-Chunk References

- The beginning of the `DCORE2_VDEC1_CS_ROM_TBL` triple is in the previous chunk, before line 42846.
- Earlier DCORE0-DCORE2 maps are outside this range, so symmetry across all DCOREs cannot be fully checked here.
- The opening header guard, includes, and earlier block definitions are outside this range.
- The generated source or hardware specification that defines the canonical Gaudi2 address map is not visible in this chunk.
- Consumers define the operational meaning of these addresses in separate files; this chunk does not show how coresight IDs, security ranges, or MMIO access helpers interpret each block.
