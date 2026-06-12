# Chunk Research: chunk_26ad6b02149f_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 41513-43940

## Scope

This chunk is a generated C preprocessor register field header for AMD NBIO 2.3 BIF configuration space masks and shifts. It contains no functions, structs, storage definitions, or executable statements. Its API surface is the set of `#define` constants named as:

`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`

The chunk starts inside the VF18 PCIe capability register group, covers complete VF19 and VF20 address blocks, and ends inside the VF21 ARI capability group.

## Register API Surface

The visible virtual function coverage is:

- VF18: partial tail of `nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp`, beginning with the final masks for `LINK_CAP2`, then covering `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X, vendor-specific PCIe capability, AER, ATS, and ARI registers through `PCIE_ARI_CNTL`.
- VF19: complete `nbio_nbif0_bif_cfg_dev0_epf0_vf19_bifcfgdecp` block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF20: complete `nbio_nbif0_bif_cfg_dev0_epf0_vf20_bifcfgdecp` block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF21: partial `nbio_nbif0_bif_cfg_dev0_epf0_vf21_bifcfgdecp` block, from `VENDOR_ID` through the first mask in `PCIE_ARI_CAP`.

The macros expose bit positions and masks for standard PCI configuration fields:

- Identification and command/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class registers, cache line, latency, header, BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: MSI capability list/control/address/data/mask/pending registers and MSI-X capability list/control/table/PBA registers.
- Vendor-specific PCIe capability: enhanced capability list, VSEC header, and two scratch registers.
- Advanced Error Reporting: AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log words, and TLP prefix log words.
- Address translation and routing capabilities: ATS enhanced capability/cap/control and ARI enhanced capability/cap/control. VF21's ARI cap is incomplete in this chunk.

## Control Flow

There is no runtime control flow. The effective "flow" is textual inclusion by C/C++ translation units that need these generated bit constants. Call sites are expected to combine a register value with the matching `_MASK` and `_SHIFT` macros for field extraction or update.

The chunk follows a repeated declaration order per VF address block. For the complete VF19 and VF20 blocks, the sequence is conventional PCI header fields, PCIe capability fields, MSI/MSI-X fields, vendor-specific extended capability fields, AER fields, ATS fields, and ARI fields. VF18 and VF21 are partial because the chunk boundary cuts through larger generated output.

## State

This chunk defines compile-time constants only. It introduces no mutable state, no static data, and no symbols with linkage.

State represented by the macros lives in hardware registers, not in this header. The field names indicate PCIe state such as command enables, error statuses, link status, MSI/MSI-X configuration, AER logs, ATS enablement, and ARI grouping. Consumers must use the proper register address definitions from companion headers when reading or writing hardware.

## Dependencies

The macros depend on naming and layout consistency with companion AMD register headers, typically address-offset headers for the same ASIC/IP block. This file supplies field masks and shifts only; it does not define register addresses or access helpers.

The generated constants are consumed through the C preprocessor and therefore depend on include order only to the extent that users include this file or a wrapper before referencing the macro names. There are no in-file includes visible in this chunk.

The underlying semantic dependency is the NBIO 2.3 hardware register specification for `nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp` through `vf21_bifcfgdecp`. The repeated VF layout implies that drivers can use corresponding VF-specific register address macros plus these masks/shifts to access per-virtual-function PCIe configuration fields.

## Risks

- Because this is generated hardware-interface data, any incorrect mask or shift can silently corrupt field extraction or writes. The most sensitive fields in this chunk include command bits, bus mastering, MSI/MSI-X enable/mask bits, AER status/mask/severity bits, ECRC enables, ATS enablement, and ARI controls.
- Macro names are long and highly repetitive. Manual edits are error-prone, especially across VF19/VF20/VF21 copies where the same register fields differ only by VF number.
- Masks use `L`-suffixed constants. On normal kernel-supported targets this is expected, but consumers should still treat them as register-width constants and avoid signed arithmetic surprises in ad hoc code.
- The chunk boundary leaves incomplete logical register definitions at both ends. Any per-chunk analysis that assumes all registers are complete would miss the leading VF18 `LINK_CAP2` shift definitions and the trailing VF21 `PCIE_ARI_CAP` remaining masks plus `PCIE_ARI_CNTL`.
- There are no local compile-time assertions tying `_SHIFT` and `_MASK` values together. Correctness relies on generator accuracy and downstream build coverage.

## Unresolved Cross-Chunk References

- Lines before 41513 contain the beginning of the VF18 block, including `DEVICE_CNTL2`, `DEVICE_STATUS2`, the `LINK_CAP2` comment, and the `LINK_CAP2` shift definitions plus early masks. This chunk starts with the remaining `LINK_CAP2` masks before `LINK_CNTL2`.
- Lines after 43940 complete `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_CAP` with `ARI_ACS_FUNC_GROUPS_CAP_MASK` and `ARI_NEXT_FUNC_NUM_MASK`, then define `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_CNTL`. The following chunk also begins the VF22 address block.
- The matching register-address definitions are not visible in this chunk. Consumers need the corresponding NBIO 2.3 offset/header files to map these mask/shift macros to actual MMIO or configuration-space offsets.
- Whole-file context is needed to confirm the complete VF range and whether each VF block is generated identically outside this slice.
