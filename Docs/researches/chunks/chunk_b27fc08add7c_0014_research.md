# Chunk Research: chunk_b27fc08add7c_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 31910-34356

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains C preprocessor constants for PCIe configuration-space bitfields on SR-IOV virtual-function endpoint blocks, not executable driver logic.

The range starts at the tail of `BIF_CFG_DEV0_EPF0_VF7_1` PCIe ATS/ARI capability definitions, covers complete repeated `BIF_CFG_DEV0_EPF0_VF8_1`, `VF9_1`, and `VF10_1` PCI config blocks, then enters `BIF_CFG_DEV0_EPF0_VF11_1` and stops inside `PCIE_UNCORR_ERR_STATUS`. The chunk boundaries therefore split the generated VF7 and VF11 register families.

## APIs And Data Defined

- Public API surface is 2,133 `#define` macros in generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` form.
- The visible macros consist of 1,072 shift definitions and 1,061 mask definitions. The imbalance is a chunk-boundary artifact: line 34356 ends after several VF11 uncorrectable-error status shifts, while the matching masks continue after this range.
- Register comments identify 302 visible register groups: 5 for the VF7 tail, 79 each for VF8, VF9, and VF10, and 60 for the partial VF11 block.
- The visible address blocks are `nbio_nbif_bif_cfg_dev0_epf0_vf8_bifcfgdecp`, `nbio_nbif_bif_cfg_dev0_epf0_vf9_bifcfgdecp`, `nbio_nbif_bif_cfg_dev0_epf0_vf10_bifcfgdecp`, and `nbio_nbif_bif_cfg_dev0_epf0_vf11_bifcfgdecp`.
- VF8/VF9/VF10 each define the same PCI configuration and extended capability layout: vendor/device IDs, command/status, revision/class/header/BIST, BARs 1-6, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, PCIe capability, device/link capability-control-status registers, PCIe capability 2 registers, slot capability 2 placeholders, MSI and MSI-X capability fields, vendor-specific enhanced capability fields, AER fields, header/TLP prefix logs, ATS capability/control, and ARI capability/control.
- The VF7 tail only includes `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.
- The partial VF11 block covers the same standard PCI config prefix through vendor-specific enhanced capability, AER enhanced capability list, and the beginning of `PCIE_UNCORR_ERR_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata.

The typical consuming flow is:

1. AMDGPU or PowerPlay code includes `nbio_6_1_offset.h` for register addresses and `nbio_6_1_sh_mask.h` for field positions and masks.
2. Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and SOC15/MMIO read-write helpers token-paste the register and field names to obtain these `__SHIFT` and `_MASK` constants.
3. Runtime code reads or updates NBIO/PCIe registers using the generated offsets plus these field layouts.

This chunk affects runtime behavior indirectly. Incorrect constants can still compile while causing the driver to interpret or program the wrong PCIe VF capability, MSI/MSI-X, AER, ATS, ARI, BAR, command/status, or link-control bit.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time layout for NBIO hardware state exposed through device 0, endpoint PF0, virtual functions 7 through 11.
- Consumer-visible state includes PCI command/status enable bits, class/revision identifiers, BAR and ROM base fields, interrupt metadata, PCIe payload/read-request/link settings, FLR and pending-transaction state, completion timeout and LTR/OBFF controls, MSI/MSI-X enable/table/PBA data, AER status/mask/severity fields, captured TLP/header logs, ATS queue/STU/ATC controls, and ARI function group controls.
- `VF8`, `VF9`, `VF10`, and `VF11` prefixes are part of the API and select distinct virtual-function register instances even when the field names and numeric masks are repeated.

## Dependencies

- Direct include users found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- The matching offset/default peers are `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and related SMN/register headers. This file supplies only field shifts and masks, not register addresses or reset values.
- Runtime semantics depend on AMDGPU register helpers and higher-level NBIO, SR-IOV, virtualization, reset, interrupt, and PCIe management code outside this chunk.
- The authoritative source for these values is the generated ASIC register database; this chunk does not document hardware behavior beyond field names and bit positions.

## Risks And Invariants

- Exact numeric values are the core invariant. A single wrong shift or mask can silently corrupt PCIe configuration handling for one virtual function.
- Token spelling is API. Renaming a register prefix, field token, `__SHIFT` suffix, or `_MASK` suffix can break token-pasted consumers even if values remain correct.
- VF instance prefixes must not be mixed with another VF instance's offset. The repeated layouts make copy/paste mistakes easy to miss in review.
- Shift/mask pairs should align at file scope. Missing masks for the final VF11 `PCIE_UNCORR_ERR_STATUS` fields are expected from this chunk boundary, not necessarily file-level defects.
- Some status fields may be write-one-to-clear, sticky, latched, or hardware-owned, especially AER, MSI/MSI-X pending, transaction-pending, link-status, and header-log fields. Those access semantics are not represented by these macros.
- Reserved slot capability/control/status 2 fields and full-width scratch/log fields should be preserved exactly; consumers may depend on generated names even where the hardware semantics are opaque.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the preceding VF7 capability chain, including `PCIE_TLP_PREFIX_LOG*` and `PCIE_ATS_ENH_CAP_LIST`, which lead into the VF7 ATS/ARI tail visible here.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS` masks and continue through the remaining VF11 AER, header-log, TLP-prefix, ATS, and ARI definitions.
- Offset definitions for these VF registers are outside this file slice and must be resolved in `nbio_6_1_offset.h` or related generated NBIO address headers.
- Default/reset values for the same VF8-VF11 registers are outside this chunk in `nbio_6_1_default.h`.
- The code paths that actually enumerate, expose, mask errors for, reset, or configure these SR-IOV virtual-function PCIe capabilities are outside this generated header region.
