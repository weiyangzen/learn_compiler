# Chunk Research: chunk_69bcac118fcb_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 110725-113144

## Scope

This chunk is part of a generated AMD NBIO register shift/mask header. It contains only C preprocessor constants: `#define` names for register bitfield shifts and bit masks. There are no functions, structs, executable statements, or runtime control-flow constructs in this slice.

The covered namespace is PCI/PCIe configuration space for SR-IOV virtual functions under `BIF_CFG_DEV0_EPF0_*_1`:

- Tail of `VF17_1`, starting in the middle of `BIF_CFG_DEV0_EPF0_VF17_1_PCIE_CAP`.
- Complete `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp`.
- Complete `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf19_bifcfgdecp`.
- Partial `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf20_bifcfgdecp`, ending in the middle of `BIF_CFG_DEV0_EPF0_VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`.

## APIs and Data Surface

The public surface is macro-only. Each register field generally has two exported constants:

- `...__FIELD__SHIFT`: bit offset of the field.
- `...__FIELD_MASK`: bit mask for extracting or updating the field.

Consumers elsewhere in the AMDGPU driver can include this header and combine these constants with register read/write helpers, usually by masking raw register values and shifting fields into position. This chunk does not define the register addresses themselves; it only supplies per-field bit layout metadata.

The major PCI/PCIe groups visible here are:

- PCI header/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers including 64-bit variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- Address Translation Services and Alternative Routing-ID Interpretation: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

## Control Flow

There is no runtime control flow. The effective "flow" is declaration order:

1. The chunk begins with the last `VF17_1_PCIE_CAP` masks and continues through remaining VF17 PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI macros.
2. It then starts the `VF18_1` address block and declares a full repeated PCI/PCIe layout.
3. It repeats the same full layout for `VF19_1`.
4. It starts `VF20_1` and proceeds from base PCI config fields through MSI/MSI-X and vendor-specific extended capability fields.
5. The chunk stops after the three `VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` shift macros; the corresponding masks and following AER fields are outside this chunk.

## State and Semantics

The header does not store mutable state. It encodes static hardware register layout state: bit offsets and masks for PCI/PCIe configuration registers exposed per virtual function.

The repeated VF blocks are structurally nearly identical. Important semantic field families include:

- Function enable/control bits in `COMMAND`, such as I/O access, memory access, bus master, parity response, SERR, and interrupt disable.
- PCI status bits for interrupt, capability list presence, target/master abort, system error, and parity error.
- PCIe device capability/control/status bits for payload size, relaxed ordering, extended tags, no-snoop, FLR, completion timeout, atomic operations, LTR, OBFF, emergency power reduction, 10-bit tags, and TLP prefix controls.
- Link capability/control/status bits for supported/current link speed, width, ASPM/PM, link disable/retrain, common clock, bandwidth interrupts, equalization, DRS, and crosslink-related fields.
- MSI/MSI-X fields for message enablement, message address/data, vector masks, pending bits, MSI-X table/PBA BAR indicator, offsets, table size, function mask, and enable.
- AER fields for uncorrectable/correctable error status, masks, severity, ECRC controls, header logging, and TLP prefix logs.
- ATS/ARI fields for invalidate queue depth, ATC enable, function group capability/control, and next function number.

## Dependencies

This chunk depends on conventional PCI/PCIe register semantics and on adjacent generated header sections for completeness. The macros are useful only together with:

- Register address definitions for the same `BIF_CFG_DEV0_EPF0_VF*_1_*` registers, likely in companion `*_d.h`, `*_offset.h`, or neighboring generated ASIC headers.
- AMDGPU register access helpers that read/write NBIO/BIF config space and apply these masks/shifts.
- Neighboring chunks of this same file, because this slice starts and ends inside logical register blocks.

There are no include directives or direct references to C symbols in this range.

## Risks

- Boundary incompleteness: `VF17_1_PCIE_CAP` is only partially present at the start, and `VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` is only partially present at the end. Any consumer report or generated index must merge adjacent chunks before treating those registers as complete.
- Generated-name collisions are unlikely inside one header because each macro is VF-qualified, but the naming pattern is extremely repetitive. Manual edits would be high-risk because a wrong VF number, field suffix, mask, or shift could silently target the wrong virtual function field.
- Several mask names contain duplicated semantic suffixes by construction, for example `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. This is expected from a register named `*_MASK` containing fields named `*_MASK`, but downstream string parsers may misinterpret it.
- Some field names preserve odd generated spelling such as `DRS_SUPPORTEDRESERVED`. Treat these as generated ABI names; normalizing them would break existing includes.
- Literal suffixes vary by field width, for example `0xFFFFL`, `0xFFFFFFFFL`, and smaller 16-bit masks. Consumers should not infer register width solely from suffix style; use the register definition context.

## Unresolved Cross-Chunk References

- Lines before 110725 contain the beginning of `BIF_CFG_DEV0_EPF0_VF17_1_PCIE_CAP`, including its comment and shift definitions. This chunk contains only `SLOT_IMPLEMENTED_MASK` and `INT_MESSAGE_NUM_MASK` from that register.
- The full beginning of the `VF17_1` address block, including base PCI config fields up through most of `PCIE_CAP`, is outside this chunk.
- Lines after 113144 contain the rest of `BIF_CFG_DEV0_EPF0_VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, starting with its masks, and likely the following `VF20_1` AER/ATS/ARI registers.
- Any final per-file report should reconcile the repeated VF17/VF18/VF19/VF20 structure with adjacent VF blocks to confirm whether all virtual functions share identical field layouts.
