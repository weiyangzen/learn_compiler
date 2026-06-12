# Chunk Research: chunk_9b7f397f8047_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`  
Line range: 1-2881

## Scope

This chunk is the opening slice of the generated-style AMD NBIO 7.0 default-register header. It contains the AMD MIT-style license, the `_nbio_7_0_DEFAULT_HEADER` include guard start, and 2,794 visible `#define` constants ending in `_DEFAULT`.

The range is pure preprocessor data. It defines reset/default values for NBIO/NBIF/IOMMU/PCIe configuration-space and related register blocks, grouped by `// addressBlock:` comments. It does not define C functions, structs, enums, storage, inline helpers, or executable code.

The chunk starts at the top of the file and ends inside the `nbio_pcie0_bifplr4_cfgdecp` address block. That block begins at line 2748 and continues beyond this chunk until the next address block, `nbio_pcie0_bifplr5_cfgdecp`, at line 2920.

## APIs And Data Defined

The only exported API surface is macro constants of the form:

- `cfg..._DEFAULT`, for PCI configuration-space style defaults.
- `cfg..._W_DEFAULT`, for writable/shadow/write-view defaults in some blocks.

Visible address blocks in this range:

- `nbio_iohub_nb_nbcfg_nb_cfgdec` at lines 25-74: NB configuration defaults, including vendor/device/command/status fields, adapter ID `0x15d01022`, SMN index/data windows, scratch registers, PCI arbitration, DRAM slot registers, mutexes, and performance counter control.
- `nbio_iohub_iommu_l2_iommul2cfg` at lines 75-122: IOMMU L2 PCI/config defaults, including AMD vendor/device ID values `0x1022/0x15d1`, interrupt pin, capability/MMIO control, poison/DVM control, SMMU ID registers, and AIDR/IIDR defaults.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` at lines 123-372: two root-complex bridge configuration blocks. They cover standard PCI bridge fields, interrupt line/pin, PMI, PCIe capability, link/device status, MSI, SSID/MSI mapping, vendor-specific enhanced capabilities, VC, device serial number, AER, secondary PCIe, lane equalization, and ACS defaults.
- `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec` and `nbio_iohub_nb_pciedummy1_pciedummy_cfgdec` at lines 373-388: small dummy PCIe config blocks with device/vendor, status/command, class/revision, and header-type defaults.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` at lines 389-1652: endpoint function defaults for device 0 functions 0-7. Function 0 is the richest block, including PCIe capabilities, MSI/MSI-X fields, BAR enhanced capability, power budget, DPA, secondary PCIe, lane equalization, ACS/ATS/page request/PASID/TPH/multicast/LTR/ARI/SR-IOV, and GPU IOV vendor-specific mailbox/context/scheduler fields. Functions 1-7 repeat much of the endpoint pattern; functions 2-7 also include USB/SATA-like fields such as `SBRN`, `FLADJ`, `DBESL_DBESLD`, `SATA_CAP_*`, and `SATA_IDP_*`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` at lines 1653-2059: endpoint function defaults for device 1 functions 0-2. These mirror the endpoint PCIe/MSI/BAR/power/AER/lane/ACS/LTR/ARI style, with device 1 function 0 exposing a broader secondary/lane set than functions 1-2.
- `nbio_pcie0_bifplr0_cfgdecp` through the beginning of `nbio_pcie0_bifplr4_cfgdecp` at lines 2060-2881: PCIe physical/logical root port defaults. Each visible port block includes bridge config fields, PCIe capability, link/device/root status, MSI/SSID, vendor-specific/VC/device serial/AER, root error reporting, TLP prefix logs, secondary PCIe, lane equalization for lanes 0-15, ACS, multicast, L1 PM substate, DPC, RP PIO, and ESM defaults.

## Control Flow

There is no runtime control flow. The only compile-time control structure in this chunk is the include guard:

- `#ifndef _nbio_7_0_DEFAULT_HEADER`
- `#define _nbio_7_0_DEFAULT_HEADER`

No `#if` feature selection, macro-generated loops, or conditional defaults appear in this range. Consumers choose which constants to use through normal C preprocessor inclusion and symbol references.

## State And Data Effects

This chunk has no direct state effects. It allocates no memory, reads no registers, writes no registers, and performs no computation.

The constants indirectly describe hardware state expectations. If consumed by initialization, reset, debug, emulation, or generated register-table code, they can affect interpretation or programming of:

- NB/NBIO identity and SMN access-window defaults.
- IOMMU L2/SMMU capability and MMIO control defaults.
- PCI root-complex bridge and endpoint config-space reset values.
- PCIe link capabilities, link status, lane equalization defaults, and enhanced capability list chaining.
- MSI/MSI-X, AER, ACS, ATS, PASID, SR-IOV, DPA, LTR, ARI, and vendor-specific capability defaults.
- Root-port error handling, RP PIO, DPC, ESM, and L1 PM substate defaults.

The constants are mostly zero, but non-zero values carry important reset-policy information. Examples visible in this chunk include adapter ID `0x15d01022`, IOMMU vendor/device IDs, PCIe capability list pointers such as `0x0000a000` and `0x0000c000`, device control `0x00002810`, link capability `0x00011c03`, link capability 2 `0x0000000e`, link control 2 `0x00000003`, AER severity `0x00440010`, corrected-error masks, lane equalization values such as `0x00007f00`, `0x00007f0f`, and `0x00007f7f`, and root-port AER/PIO masks.

## Dependencies

The header has no `#include` directives in this range. Its practical dependencies are naming and generation contracts:

- Matching NBIO 7.0 offset and shift/mask headers are needed to turn these defaults into addressable register operations. This file supplies values only, not register addresses or bit layouts.
- Consumer code must know whether a symbol belongs to a root-complex block, endpoint function block, dummy PCIe block, IOMMU block, or PCIe root-port block based on the macro prefix and address-block grouping.
- The global macro namespace means this header should only be included in contexts that intentionally target NBIO 7.0 defaults. Short generic names in the EPF0 block, such as `cfgVENDOR_ID_DEFAULT`, `cfgCOMMAND_DEFAULT`, and `cfgPCIE_CAP_DEFAULT`, are especially dependent on not mixing incompatible generated default headers in the same translation unit.

An exact direct include of `nbio_7_0_default.h` was not visible in a quick search of `sources/linux/drivers/gpu/drm/amd`, so usage may be indirect, generated, absent in this snapshot, or outside the searched tree. The macros remain part of the exported ASIC register metadata under `include/asic_reg/nbio`.

## Risks And Invariants

- The include guard does not close in this chunk; the matching `#endif` is later in the file. This range alone is not a complete standalone header.
- The chunk boundary splits `nbio_pcie0_bifplr4_cfgdecp`. Any complete inventory for BIFPLR4 requires the next chunk.
- Default-value macros must stay synchronized with the matching register offset and field-definition headers. A value assigned to the wrong generated name can silently program the wrong config-space behavior if consumed by reset or emulation code.
- The generic `cfg...` names in the first endpoint-function block have high collision risk compared with prefixed names such as `cfgBIF_CFG_DEV0_EPF1_0_...` or `cfgBIFPLR0_0_...`.
- Many PCIe enhanced-capability list defaults encode capability IDs, next pointers, or version bits in one 32-bit literal. Manual edits can corrupt capability chaining even when the literal still looks plausible.
- Repeated blocks for device/function/root-port instances are intentionally similar but not always identical. For example, root-complex, endpoint, and BIFPLR blocks use different MSI defaults, AER masks, VC status defaults, and lane equalization defaults. Bulk replacement across blocks would be risky.
- Most defaults are `0x00000000`; this makes meaningful non-zero reset values easy to miss during review.

## Unresolved Cross-Chunk References

- `nbio_pcie0_bifplr4_cfgdecp` continues after line 2881, including the rest of the BIFPLR4 PCIe multicast/L1 PM/DPC/RP PIO/ESM defaults before `nbio_pcie0_bifplr5_cfgdecp` begins at line 2920.
- Later chunks define additional BIFPLR ports, DBGU/GDC/SYSHUB/RCC/BIF/RAS/IOMMU MMIO/IOAPIC blocks, repeated NBIO groups, MSI-X tables/PBA blocks, PCIe directory blocks, shadow/devind/indirect config blocks, and the eventual include-guard close.
- The matching address/offset header and shift/mask header are outside this chunk, so this report cannot map a default macro to an MMIO or config-space address by itself.
- Actual reset sequencing, runtime register writes, and readback validation are not present here; those semantics must be resolved from consumers or generated register tooling.
