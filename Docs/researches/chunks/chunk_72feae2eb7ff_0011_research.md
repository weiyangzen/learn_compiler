# Chunk Research: chunk_72feae2eb7ff_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 24582-27030

## Scope

This chunk is a generated AMDGPU NBIO 6.1 register bitfield-mask header segment. It contains preprocessor constants only: 2,086 `#define` entries, split into 1,046 `__SHIFT` macros and 1,040 `_MASK` macros. There are no C functions, structs, enums, global variables, include directives, or runtime statements in this range.

The line range covers three adjacent register-definition areas:

- The tail of `BIF_CFG_DEV0_EPF0_1` PCIe SR-IOV and GPU IOV vendor-specific fields, starting with only the mask half of `PCIE_SRIOV_INITIAL_VFS`.
- A complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf1_bifcfgdecp` section for `BIF_CFG_DEV0_EPF1_1`, from standard PCI config-space fields through SR-IOV and GPU IOV vendor-specific fields.
- The beginning of `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` for `BIF_CFG_DEV0_EPF0_VF0_1`, ending mid-definition inside `LINK_CNTL2`.

## APIs And Exports

The public surface is the macro namespace exported by this header to AMDGPU NBIO/BIF code. Consumers can combine each register field's `__SHIFT` and `_MASK` constants with register values from the matching address header to extract or compose bitfields.

Primary macro families in this chunk:

- `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_*`: SR-IOV total/active VF counts, VF offset/stride/device ID, page-size fields, VF BAR base-address fields, and VF migration-state array offset.
- `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_*_GPUIOV`: vendor-specific GPU IOV capability/header fields, SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE/HVVM mailbox events, reset control, HVVM mailbox doublewords, context, framebuffer totals/offsets, per-VF framebuffer partitions for VF0-VF15, and scheduler doubleword payloads for UVD/VCE/GFX.
- `BIF_CFG_DEV0_EPF1_1_*`: a full endpoint-function-1 PCI config-space macro set, including vendor/device IDs, command/status, class/revision/header/BIST, BARs, adapter and ROM fields, legacy capability pointers, power-management capability/status/control, PCIe capability registers, MSI/MSI-X, vendor-specific capability, virtual-channel capability/resources, device serial number, AER status/mask/severity/capability/log fields, enhanced BAR controls, power-budgeting, DPA, secondary PCIe/link equalization, ACS, ATS, page-request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, and GPU IOV vendor-specific fields.
- `BIF_CFG_DEV0_EPF0_VF0_1_*`: the start of virtual-function-0 config-space macro definitions, covering IDs, command/status, class/revision/header/BIST, BARs, adapter/ROM/cap pointer, interrupt line/pin, PCIe capability, device/link capability/control/status, and the first PCIe Capability 2 fields through `LINK_CNTL2`.

These macros are compile-time constants. The file exposes no callable API and imposes no ABI beyond stable macro names and bit positions.

## Control Flow

There is no executable control flow. The only ordering is generated declaration order, which mirrors hardware register layout:

1. Continuation of physical function 0 SR-IOV/GPU IOV definitions.
2. Start and completion of the endpoint function 1 address block at line 24973.
3. Start of the endpoint function 0 virtual function 0 address block at line 26713.

Within each register group, the pattern is consistent: all field `__SHIFT` defines are emitted first, followed by corresponding `_MASK` defines. Multi-field registers, such as `COMMAND`, `STATUS`, AER, link capabilities, and GPU IOV interrupt registers, expose multiple field constants under one register prefix.

## State And Data Model

The chunk models hardware register state declaratively:

- Standard PCI configuration state: command enable bits, status/error flags, revision/class codes, BAR apertures, capability lists, MSI/MSI-X, and power-management fields.
- PCIe capability state: device capabilities/control/status, link capabilities/control/status, advanced capability lists, virtual channels, AER, secondary/link-equalization, ACS, ATS, PASID, page request, TPH, multicast, LTR, ARI, and SR-IOV.
- GPU IOV vendor-specific state: PF/VF enable and count shadows, per-engine interrupt enables/statuses, mailbox transmit/receive/ack state, per-VF framebuffer sizing/location, and per-engine scheduler data words.

The generated names encode the register path and field name. The numeric values encode bit offsets and masks, typically using `L`-suffixed hexadecimal constants. Widths vary from byte/word fields, such as `0xFFL` or `0xFFFFL`, to full 32-bit register masks such as `0xFFFFFFFFL`.

## Dependencies

This chunk depends on the rest of `nbio_6_1_sh_mask.h` for complete macro families at both boundaries. It also depends conceptually on sibling generated AMD ASIC register headers, especially address/offset headers that define the register addresses corresponding to these mask/shift macros.

There are no local includes in this chunk. Consumers are expected to include this header through AMDGPU register-access code and use existing bitfield helpers or direct mask/shift operations. Correct use requires matching each mask/shift macro with the corresponding NBIO 6.1 register address definition from the same ASIC register database.

## Risks

- Boundary incompleteness: line 24582 contains only `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS__SRIOV_INITIAL_VFS_MASK`; its matching `__SHIFT` is in the previous chunk. Line 27030 ends before the remaining `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2` fields and masks.
- Generated-header drift: hand-editing any value risks desynchronizing the driver from the ASIC register database and from companion address headers.
- Namespace density: the large number of similarly named PF/EPF/VF macros increases the chance of using an `EPF0`, `EPF1`, or `VF0` constant with the wrong register address.
- Width/sign assumptions: constants use `L` suffixes. Downstream code should keep operations in appropriately sized unsigned register types to avoid sign-extension or truncation surprises around masks such as `0xFFFF0000L`, `0xFFE00000L`, and `0xFFFFFFFFL`.
- Repeated structures: many EPF1 definitions mirror EPF0/VF definitions. Mechanical generation makes this consistent, but manual reviews can miss a single shifted field or mask mismatch among repeated lanes, BARs, VFs, or interrupt bits.

## Unresolved Cross-Chunk References

- Previous chunk contains the start of `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS`, including the missing `__SHIFT`, and likely earlier `EPF0_1` PCIe capability definitions that this chunk continues.
- Following chunk contains the rest of `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2`, beginning after `COMPLIANCE_SOS__SHIFT`, plus `LINK_STATUS2`, slot/MSI/MSI-X, and later VF0 capability definitions.
- The line range does not include the top-level header guard, generation metadata, or include context for the file.
- Address macros for these mask/shift definitions are outside this chunk, likely in companion NBIO 6.1 offset/header files under the same `asic_reg/nbio` generated-header tree.
