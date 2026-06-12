# Chunk Research: chunk_e269b203f7ca_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 2433-4882

## Scope

This chunk is a generated-style AMD NBIO 6.1 register bitfield mask header slice. It contains C preprocessor constants only: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` definitions grouped by `//<REGISTER>` comments. There are no functions, structs, enums, storage definitions, branches, loops, or inline helpers in this range.

The range starts immediately after the `//BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` comment, so it includes the BAR5 control field definitions but not the comment line itself. It then finishes the EPF0 PCIe configuration-space capability/register layout, switches at line 3357 to `addressBlock: nbio_nbif_bif_cfg_dev0_epf1_bifcfgdecp`, and covers EPF1 PCIe configuration-space fields through the start of the EPF1 GPUIOV HVVM mailbox `DW1` mask list. The range ends mid-register at `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1__VF2_TRN_ACK_MASK`; the remaining `DW1` masks and later EPF1 fields are outside this chunk.

Within this line range there are 2,097 `#define` lines: 1,062 shift definitions and 1,035 mask definitions. The mismatch is expected from the ending boundary, which includes all `DW1` shifts for VF0-VF15 but only the first few masks.

## APIs And Register Surface

The exported API is the macro namespace for NBIO 6.1 PCIe configuration registers on device 0 endpoint functions EPF0 and EPF1:

- EPF0 tail capability fields: BAR5/BAR6 enhanced BAR control, power budget, dynamic power allocation, secondary PCIe capability, link control 3, lane error status, per-lane equalization controls for lanes 0-15, ACS, ATS, page request, PASID, TPH requester, multicasting, LTR, ARI, SR-IOV, and vendor-specific GPUIOV capability fields.
- EPF0 GPUIOV fields: VSEC header, SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE and HVVM mailbox events, reset control, HVVM mailbox words, context state, total framebuffer sizing, offset controls, per-VF framebuffer allocation for VF0-VF15, and UVD/VCE/GFX scheduler data words.
- EPF1 standard PCI configuration fields: vendor/device IDs, command/status, revision/class codes, cache/latency/header/BIST, BAR1-BAR6, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant/max latency, vendor capability, and PCI power-management fields.
- EPF1 PCIe capability fields: PCIe capability header, device capability/control/status, link capability/control/status, second-generation device/link/slot capability/control/status registers, MSI/MSI-X message controls, virtual-channel capability/resource controls, device serial number, advanced error reporting status/mask/severity/control, header logs, TLP prefix logs, enhanced BAR controls, power budget, DPA, secondary PCIe/link equalization, ACS, ATS, page request, PASID, TPH, multicast, LTR, ARI, SR-IOV, and GPUIOV VSEC/mailbox fields.

Consumers use these definitions directly in bitwise operations or indirectly through AMDGPU register helpers such as `REG_SET_FIELD()`, `REG_GET_FIELD()`, and SOC15 MMIO access wrappers. Register address macros are not defined here; they are supplied by the companion NBIO 6.1 offset/SMN headers.

## Control Flow

There is no runtime control flow in this chunk. Its practical flow is compile-time substitution:

1. AMDGPU or power-management code includes the NBIO 6.1 address/header files plus this shift/mask header.
2. Runtime code reads, constructs, or modifies a 16-bit or 32-bit PCIe/NBIO register value.
3. Shared register helpers combine a field value with this chunk's shift and mask constants.
4. The value is written to hardware, or a read value is decoded for PCIe capability, virtualization, error-reporting, mailbox, interrupt, or resource-management handling.

The file order follows generated hardware register layout rather than executable logic. Many sections repeat the same field pattern across endpoint functions, lanes, virtual functions, capability blocks, or scheduler data words.

## State And Invariants

- This chunk defines no mutable software state. It encodes hardware ABI bit positions as preprocessor integer literals.
- Each mask/shift pair must match the same hardware field. A wrong literal compiles normally but can misprogram PCIe configuration, virtualization, error reporting, power management, or mailbox state.
- The EPF0 and EPF1 macro prefixes are separate register namespaces. Similar field names under `BIF_CFG_DEV0_EPF0_0_...` and `BIF_CFG_DEV0_EPF1_0_...` must not be treated as aliases.
- Lane equalization fields repeat for lanes 0-15 and carry downstream/upstream TX preset and RX preset hint subfields. The lane number is part of the hardware slot identity.
- SR-IOV and GPUIOV groups model virtualization state: VF enable/count, VF BAR bases, migration array offsets, per-VF framebuffer allocation, VF mailbox acknowledgements, receive-valid bits, reset controls, and GFX/UVD/VCE scheduler words.
- Interrupt enable/status field families use parallel bit positions for GFX, UVD, VCE, and HVVM mailbox events. The header does not document whether status bits are read-only, write-one-to-clear, latched, or otherwise side-effecting.
- Full-width fields such as BAR addresses, MSI addresses/masks/pending bits, AER header logs, TLP prefix logs, mailbox words, scheduler words, and framebuffer sizes use `0xFFFFFFFFL` masks with shift `0x0`.

## Dependencies

- The rest of `nbio_6_1_sh_mask.h` provides the include guard, earlier EPF0 register fields, and later EPF1 fields that complete the partially visible mailbox register.
- Companion generated headers such as `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, and `nbio_6_1_default.h` provide register addresses, SMN addresses, and reset/default data. This chunk only defines field positions.
- Runtime users include NBIO and virtualization-related AMDGPU code that includes this header, for example `drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and the Vega10/Vega12 powerplay include aggregators.
- Shared AMDGPU/SOC15 access infrastructure supplies the normal use pattern: `RREG32*`, `WREG32*`, `SOC15_REG_OFFSET()`, `REG_SET_FIELD()`, `REG_GET_FIELD()`, and related helpers.
- Full semantic contracts for field values, access permissions, reset behavior, side effects, and programming order are not present in this header and must come from generated metadata, hardware documentation, or established driver code.

## Risks

- Manual edits are high risk because this is generated hardware ABI data. Small mask or shift changes can silently affect PCIe capability advertisement, interrupt routing, AER handling, ATS/PASID/page-request behavior, SR-IOV setup, GPUIOV scheduling, or host/VF mailbox handshakes.
- The chunk begins after the BAR5 control comment and ends mid-way through the EPF1 GPUIOV mailbox `DW1` masks. Boundary-aware tooling is needed when validating complete register blocks.
- Field names can look generic across EPF0 and EPF1, but the endpoint-function prefix matters. Reusing an EPF0 field with an EPF1 register address, or vice versa, would not be caught by the C preprocessor.
- Capability-list fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` describe PCIe extended capability chaining. Incorrect values can break discovery by system software or firmware.
- Side-effect and access semantics are invisible here. Interrupt status, reset control, mailbox valid/ack bits, error status bits, page-request status, SR-IOV controls, and AER logs may have latch, clear-on-write, privilege, or sequencing requirements outside the masks.
- Some fields encode counts, sizes, offsets, page sizes, BAR size selections, or VF strides. The bit width is visible, but the units, legal values, alignment, and host/firmware ownership rules are not.

## Unresolved Cross-Chunk References

- Lines before 2433 are needed for the preceding EPF0 BAR capability/control sequence, including the `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` comment and earlier BAR1-BAR5 capability definitions.
- Lines after 4882 are needed to complete `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`; this chunk contains all VF0-VF15 `TRN_ACK`/`RCV_VALID` shifts but only masks through `VF2_TRN_ACK`.
- Register address definitions are outside this chunk, so this report cannot map each field to an MMIO/SMN/config-space offset.
- Valid enumerations, reset values, write ordering, and read/write/clear semantics for PCIe capabilities, SR-IOV, GPUIOV, AER, mailbox, and scheduler fields require external hardware metadata or downstream driver consumers.
- Direct runtime use of many long `BIF_CFG_DEV0_EPF*` PCIe config macros is not visible from this chunk alone; some definitions may exist for generated-header completeness or firmware/hypervisor paths rather than obvious local C references.
