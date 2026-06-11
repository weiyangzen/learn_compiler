# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h/chunk-3338337ecd85-00001-of-00002_research.md` |
| 2 | 262144-272649 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h/chunk-3338337ecd85-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3338337ecd85-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for UMC 6.7.0. It contains only preprocessor constants: an include guard, license block, address-block comments, register offset macros, and matching `_BASE_IDX` macros. There is no executable code, type definition, or inline helper in the visible portion.

Important symbols are the `regMCA_UMC_UMC0_MCUMC_*` machine-check/UMC status registers and many `regUMCCH{channel}_{umc}_*` channel decoder registers. The visible channel groups cover UMC0 through UMC3 and channels 0 through at least 7 in repeated address blocks. Common register families include chip-select decode registers (`BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`), address hash bank registers (`AddrHashBank0` through `AddrHashBank5`), ECC controls/counters (`EccCtrl`, `UmcLocalCap`, `EccErrCntSel`, `EccErrCnt`), and performance monitor controls/counters (`PerfMonCtlClk`, `PerfMonCtrClk_{Lo,Hi}`, `PerfMonCtl1..8`, `PerfMonCtr1..8_{Lo,Hi}`).

The only visible dependency is the C preprocessor. Consumers are expected to include this header and use the constants with AMDGPU register access infrastructure elsewhere. The `_BASE_IDX` companion macros are significant: the same apparent low offset can map through different base-index windows, especially where channels 4 and later reuse offsets with `_BASE_IDX 1`. This means the register identity is the pair of offset macro plus base index, not just the numeric offset.

The integration role is hardware ABI binding: these constants encode the ASIC register map used by driver code for memory-controller setup, ECC/error reporting, address decoding, and performance monitoring. Since the file sits under `include/asic_reg/umc`, it is likely shared by multiple AMDGPU implementation files that need stable symbolic names for UMC registers.

Main risks are correctness and drift. A wrong hex value or wrong `_BASE_IDX` would silently target the wrong hardware register. The repetition makes copy/paste or generator defects hard to spot manually. Several groups are not identical: early UMC0 channel 0-3 groups include `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`, while later visible groups often omit those names and mostly expose decode, ECC counter, and perf monitor registers. Code using these macros must not assume every channel group has the same symbol set. This chunk also ends mid-definition at `regUMCCH6_3_PerfMonCtr5_Hi`, so the file is incomplete here and later symbols/closing guard are not visible.

Study notes: read this as data, not logic. The address-block comments give useful human grouping by UMC instance and channel. For audits, compare patterns within each channel group: channel increments generally add `0x400`-style spacing in the macro values, and UMC instance groups jump by larger regions such as `0x40000`, `0x80000`, `0xc0000`, `0x100000`, `0x140000`, and `0x180000`. Always preserve the macro names and paired `_BASE_IDX` values when refactoring consumers.

### Chunk 2: `chunk-3338337ecd85-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`

This chunk is the tail of an ASIC register-offset header for AMD UMC 6.7.0. It defines preprocessor constants for memory-controller channel register addresses, with the visible portion finishing `UMCCH6_3` performance-monitor entries and then giving a fuller block for `UMCCH7_3`. The file ends immediately after these macros with `#endif`, so this is clearly a generated/register-map style header rather than executable logic.

Important symbols in view are the `regUMCCH7_3_*` macros and their paired `*_BASE_IDX` macros. The `// addressBlock: umc_w_phy_umc3_umcch7_umcchdec` and `// base address: 0x753000` comments annotate the register block. The visible register groups are:
- Address mapping/configuration: `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, `AddrHashBank0` through `AddrHashBank5`
- ECC accounting: `EccErrCntSel`, `EccErrCnt`
- Performance monitoring: `PerfMonCtlClk`, `PerfMonCtrClk_Lo/Hi`, then `PerfMonCtl1..8` with matching `PerfMonCtr1..8_Lo/Hi`

Dependencies are purely compile-time in this chunk: C preprocessor consumers include this header and use these numeric offsets when issuing MMIO/register accesses elsewhere. The split `Lo`/`Hi` counters imply 64-bit counter values represented as two register reads. The uniform `*_BASE_IDX 1` values likely feed a shared register-indexing scheme, but this chunk alone does not show how that index is consumed.

Integration role: this header is ABI-relevant low-level plumbing. It provides the canonical offsets that other driver code must use to configure chip-select address mapping, inspect ECC error counters, and drive per-channel performance monitoring for this UMC instance. Because the names are channel-instance specific (`UMCCH7_3`), higher-level code likely selects among many such constants based on hardware topology rather than computing offsets ad hoc.

Risks and study notes:
- This is highly repetition-driven data; any manual edit risks silent misaddressing.
- The counter pairs require correct read ordering/combining in consumers to avoid torn 64-bit values.
- The naming pattern is the main thing to learn: channel prefix, functional block, then register role.
- The transition from `UMCCH6_3_*` to `UMCCH7_3_*` suggests the file is organized as repeated per-channel register tables.
