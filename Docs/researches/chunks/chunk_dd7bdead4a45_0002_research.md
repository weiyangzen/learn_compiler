# Chunk Research: chunk_dd7bdead4a45_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 2468-4970

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants that describe bit positions and bit masks for PCI/PCIe configuration-space and NBIO register fields. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP`, covers the tail of the Dev1 RC0 PCIe capability field definitions, then switches through address blocks for `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec`, `nbio_iohub_nb_pciedummy1_pciedummy_cfgdec`, `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, and the beginning of `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`. It ends inside `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.

## APIs And Data Defined

- The API surface is macro-only. Names generally follow `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This requested range has 2,149 visible `#define` lines: 1,077 shift macros and 1,072 mask macros. The mismatch is expected because the requested line range starts and ends inside logical register groups.
- The first visible group is partial: `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP` only includes `PORT_ARB_TABLE_OFFSET__SHIFT` plus four masks; its earlier shift definitions are before line 2468.
- Dev1 RC0 PCIe capability coverage includes VC resources, device serial number, advanced error reporting, root error status, TLP/header logs, secondary PCIe capability, lane equalization for lanes 0-15, ACS capability/control, and related error-mask/severity fields.
- The PCIE dummy blocks define compact vendor/device, status/command, class/revision, and header-type masks for two dummy config decoders.
- The Dev0 EPF0 block initially uses unprefixed register names such as `COMMAND__BUS_MASTER_EN_MASK`, `STATUS__CAP_LIST_MASK`, and `PCIE_CAP__DEVICE_TYPE_MASK`. This is visible under the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block and differs from the later `BIF_CFG_DEV0_EPF1_0_*` prefix style.
- Dev0 EPF0 coverage includes standard PCI config header fields, PM capability, PCIe capability, MSI/MSI-X, vendor-specific capability, virtual channel, AER, BAR capability, power budget, DPA, secondary PCIe, ACS, ATS, Page Request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, and GPU IOV vendor-specific fields.
- GPU IOV vendor-specific macros cover SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE and HVVM mailbox events, soft PF FLR reset control, HVVM mailbox DW0-DW2 handshake bits, context/FB allocation metadata, per-VF FB offset/size fields for VF0-VF15, and UVD/VCE/GFX scheduling doublewords.
- The Dev0 EPF1 block begins at line 4769 and covers the standard PCI header, vendor capability, PM capability, PCIe capability list/capability, and the beginning of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.

## Control Flow

There is no runtime control flow inside this chunk. The control-flow relevance is indirect:

1. Consumers include `nbio_7_0_sh_mask.h` together with the matching NBIO offset/default headers.
2. Driver code uses field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, and direct mask/shift operations.
3. Those helpers paste the register and field tokens into the macro names from this header.
4. The resulting constants select, extract, or update individual bits in MMIO or PCIe config-space register values.

Known direct include sites in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`. The macros in this exact chunk are therefore part of the compile-time contract used by AMDGPU NBIO, SOC15, and SMU10-related code, even though many individual fields may be referenced only through generated token-pasting patterns or by sibling ASIC tables.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware state layout in PCIe/NBIO registers. Any state change occurs only when a consumer uses these masks and shifts with a hardware read/write helper.
- Dev1 RC0 fields can affect or report PCIe virtual-channel setup, AER status/masking/severity, root error reporting, equalization state, lane error status, and ACS behavior.
- Dev0 EPF0 and EPF1 standard config fields describe command/status enables, BARs, class/revision identifiers, PM state, PCIe link/device capabilities, MSI/MSI-X tables, and SR-IOV-visible capabilities.
- GPU IOV fields describe virtualization control/status state: VF enable/count shadowing, interrupt enable/status bits, PF FLR trigger, mailbox valid/ack bits, per-VF framebuffer partition fields, and scheduling metadata.
- Masks with all-bit values such as `0xFFFFFFFFL` represent whole-register fields such as serial numbers, header/TLP logs, MSI masks/pending bits, and BAR or scheduling data words.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, supplies register offsets. This chunk only supplies field layout.
- The matching default header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`, supplies reset/default values for related registers.
- The include guard and file-level license/header are outside this chunk but are required for the full header to compile cleanly.
- Consumers depend on AMDGPU register helpers and macros from surrounding driver infrastructure, including SOC15/NBIO read/write helpers and field update helpers.
- Several field groups mirror PCI Express capability structures. Correct interpretation also depends on PCIe architectural semantics for AER, VC, ACS, ATS, PASID, SR-IOV, MSI/MSI-X, and power-management capabilities.

## Risks And Invariants

- Exact macro names are part of the API. Renaming or prefix-normalizing the unprefixed Dev0 EPF0 macros would break token-pasting consumers even if the numeric masks stay unchanged.
- Every field needs a coherent shift/mask pair across the full file. This chunk alone has incomplete pairs at both boundaries because the line range starts in `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP` and ends in `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP`.
- Numeric mask fidelity is critical. A wrong bit mask in command, status, AER, ACS, SR-IOV, or mailbox fields can silently program or report the wrong hardware bit.
- Repeated PCIe capability shapes are intentional. For example, BAR1-BAR6 control fields and lane 0-15 equalization fields repeat the same layout with different register names. Duplicate-looking masks should not be collapsed unless the generator and all token-pasting consumers are accounted for.
- Some field names encode hardware generation terminology, such as UVD/VCE scheduling fields and GPU IOV mailbox bits. Treating them as generic software abstractions risks changing ABI-facing or firmware-facing behavior.
- The unprefixed Dev0 EPF0 names are globally visible C macros. They can collide with generic names in other generated headers if include ordering changes, so the existing include topology is part of the practical contract.
- Because this is generated hardware-description data, manual edits are high risk and hard to validate without the original register database or hardware/ASIC tests.

## Unresolved Cross-Chunk References

- Lines before 2468 contain the start of `BIF_CFG_DEV1_RC0_PCIE_VC0_RESOURCE_CAP`, including its earlier shift definitions.
- Lines after 4970 contain the remaining masks for `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP` and the rest of the Dev0 EPF1 PCIe capability/configuration block.
- The full include guard, earlier NBIO register families, later NBIO register families, and closing `#endif` are outside this chunk.
- The exact register offsets for all fields are outside this file and must be resolved through `nbio_7_0_offset.h`.
- Runtime behavior depends on consumers in AMDGPU, SOC15, SMU10, virtualization, PCIe, and firmware-management code; this chunk only exposes the bitfield constants those consumers use.
