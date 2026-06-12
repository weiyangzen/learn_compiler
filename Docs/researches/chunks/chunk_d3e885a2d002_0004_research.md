# Chunk Research: chunk_d3e885a2d002_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 7317-9753

## Scope

This chunk is a generated-style slice of the AMD NBIO 6.1 register shift/mask header. It exports C preprocessor constants for PCIe configuration-space fields under `BIF_CFG_DEV0_EPF0_*`, mainly virtual-function config blocks for `VF2`, `VF3`, `VF4`, and the beginning of `VF5`, plus the tail of `VF1`.

There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range. The visible API surface is 2,137 `#define` constants: 1,066 `__SHIFT` definitions and 1,071 mask definitions. Most registers have a paired set of field shift and field mask macros; the mismatch is from chunk boundaries and mask names that themselves include `MASK`, such as `*_ERR_MASK__*_MASK_MASK`.

The range begins in the middle of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` and ends in the middle of `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2`.

## APIs And Data Defined

The exported API is the macro naming convention:

- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT` gives the low bit position of a field.
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.
- For registers whose names or fields include `MASK`, generated names can contain doubled wording such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`.

Visible register groups:

- Tail of `VF1` advanced error reporting: uncorrectable error mask fields, uncorrectable severity, correctable status/mask, AER capability/control, TLP header logs, TLP prefix logs, ATS enhanced capability/cap/control, and ARI enhanced capability/cap/control.
- Complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf2_bifcfgdecp`: PCI config ID/class/header/BIST/BAR/ROM/capability fields, PCIe capability and device/link controls, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI fields for `VF2`.
- Complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf3_bifcfgdecp`: the same generated PCIe VF register families for `VF3`.
- Complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf4_bifcfgdecp`: the same generated PCIe VF register families for `VF4`.
- Start of `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf5_bifcfgdecp`: standard PCI config and PCIe capability fields through most of `DEVICE_CNTL2`; later `VF5` registers are outside this chunk.

Major fields covered include command/status enables, interrupt status, BAR apertures, PCIe link capabilities/control/status, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, MSI/MSI-X table/PBA fields, vendor-specific headers/scratch registers, AER uncorrectable/correctable error status/masks/severity, ECRC and multi-header logging controls, ATS invalidate and ATC enable, and ARI function group controls.

## Control Flow

There is no runtime control flow and no preprocessor branching in this chunk. The ordering is generated register-map order:

1. Finish the visible tail of the `VF1` PCIe AER/ATS/ARI block.
2. Define the complete `VF2` config-decode block.
3. Define the complete `VF3` config-decode block.
4. Define the complete `VF4` config-decode block.
5. Start the `VF5` config-decode block and stop during `DEVICE_CNTL2`.

Runtime behavior lives in consumers that include this header, combine these masks with matching register offsets, and call AMDGPU register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read hardware, write hardware, allocate memory, mutate driver state, or take locks.

The constants indirectly affect hardware state when consumers use them to extract, compose, or update NBIO PCIe configuration registers. Incorrect values in this range would affect VF PCIe configuration, including device command/status reporting, BAR decoding, link configuration and status interpretation, MSI/MSI-X setup, advanced error reporting, ATS, ARI, completion timeout policy, atomic operation policy, ID-based ordering, LTR, and OBFF.

The default reset values for some matching registers are defined elsewhere, for example `nbio_6_1_default.h`; this chunk only defines bit positions and masks.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` provides the matching `cfgBIF_CFG_DEV0_EPF0_*` register offsets used with these field masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` provides generated default values for corresponding NBIO 6.1 registers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header and is the primary NBIO 6.1 implementation consumer.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c` includes this header for SR-IOV/MxGPU-related ASIC initialization paths.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` and `vega12_inc.h` include the NBIO 6.1 offset/default/sh_mask bundle for power-management code paths.
- AMDGPU register helper macros and PCIe/NBIO programming code depend on these constants being synchronized with the offset header, default header, and hardware register database.

## Risks And Invariants

- Boundary risk: line 7317 starts after the beginning of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`, so the first visible register is missing earlier shift definitions and context from the previous chunk.
- Boundary risk: line 9753 stops before `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2__END_END_TLP_PREFIX_BLOCKING_MASK` at line 9754 and before all later `VF5` status/link/MSI/AER/ATS/ARI groups.
- The generated pairing between each `__SHIFT` and mask macro is an invariant. Consumers usually shift values by `__SHIFT` and mask with the paired `_MASK`; a mismatched pair can silently corrupt field extraction or writes.
- Many fields are repeated verbatim across `VF2`, `VF3`, `VF4`, and `VF5`. Instance-number errors are easy to miss because only the `VF<n>` token changes while bit positions often remain identical.
- AER fields include write-sensitive error status, mask, and severity surfaces. Incorrect masks could hide fatal/nonfatal errors, misclassify errors, or clear/report the wrong PCIe condition.
- Control fields such as `INITIATE_FLR`, `ARI_FORWARDING_EN`, `ATOMICOP_REQUEST_EN`, `ATOMICOP_EGRESS_BLOCKING`, `IDO_REQUEST_ENABLE`, `IDO_COMPLETION_ENABLE`, `LTR_EN`, and `OBFF_EN` represent real PCIe behavior changes when written by consumers.
- This header uses a global macro namespace. Including mismatched ASIC-generation NBIO headers in the same translation unit risks duplicate macro definitions or using masks from the wrong hardware generation.
- Generated register metadata must stay aligned with silicon documentation. Local source review can verify structure and naming, but not prove every bit position is correct for the ASIC.

## Unresolved Cross-Chunk References

- The start of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` is before this range, including earlier fields such as DLP, surprise-down, poisoned TLP, flow-control, and completion-error entries.
- The file-level license, include guard, earlier NBIO register families, and earlier virtual-function blocks are outside this chunk.
- The remainder of `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2` follows immediately after this chunk, and `VF5` continues with device status, link capability/control/status, MSI/MSI-X, vendor-specific, AER, ATS, and ARI fields.
- Later chunks likely continue additional VF config blocks after `VF5`; this chunk alone cannot establish the full VF count or whether later instances diverge.
- Actual register access sequencing, locking, polling, and SR-IOV policy are not present in this macro-only slice and must be resolved in consumers such as `nbio_v6_1.c`, `mxgpu_ai.c`, powerplay code, and the matching offset/default headers.
