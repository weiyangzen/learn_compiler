# Chunk Research: chunk_35c3fb5b95f2_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 31731-34201

## Scope

This chunk is part of the generated AMD NBIO 7.0 register field mask header. It defines C preprocessor constants for register bit positions and masks using the generated pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, structs, runtime branches, or algorithms in this range; the exported surface is the macro namespace consumed by AMDGPU/NBIO code and generic register write/read helpers.

The requested range contains 2,135 `#define` entries: 1,068 `_SHIFT` constants, 1,067 `_MASK` constants, covering 313 visible register names. It begins in the middle of the `BIF_CFG_DEV0_RC1_SLOT_STATUS` register definition, with only the trailing mask constants visible, and ends in the middle of `BIF_BX_PF0_INTERRUPT_CNTL`, with its mask constants and following PF0 BIF controls outside this chunk.

## Address Blocks And Register Families

Visible address block markers inside this range:

- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` at line 32475.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` at line 33634.
- `nbio_nbif0_bif_bx_pf_SYSDEC` at line 33648.
- `nbio_nbif0_rcc_strap_BIFDEC1` at line 33816.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1` at line 33836.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` at line 34045.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` at line 34079.
- `nbio_nbif0_bif_bx_pf_BIFDEC1` at line 34116.

Before the first visible address-block marker, the chunk continues the `BIF_CFG_DEV0_RC1` root-complex PCI configuration register family from an earlier portion of the same file. The chunk then provides a nearly full mirrored `BIF_CFG_DEV1_RC1` PCI configuration capability set, followed by PF0 MMIO index/data windows, BIOS scratch registers, interrupt controls for RLC/VCE/UVD, graphics MMIO remap CAM registers, RCC strap/control registers, endpoint/downstream PCIe controls, and the beginning of PF0 BIF decode controls.

## API Surface

The macros are compile-time constants for packing and extracting fields from 16-bit and 32-bit PCI/NBIO hardware registers. Typical consumers pair these masks and shifts with register offset macros from `nbio_7_0_offset.h`, construct values as `field_value << REGISTER__FIELD__SHIFT`, mask them with `REGISTER__FIELD_MASK`, and read or write MMIO/PCI config state through AMDGPU register helpers.

Major macro groups visible in this chunk:

- `BIF_CFG_DEV0_RC1_*` PCIe capability, MSI, vendor-specific, VC, AER, link equalization, and ACS fields. This includes root control/status, device/link/slot capability v2 fields, MSI message address/data fields, subsystem ID, MSI map, vendor-specific enhanced capability headers, virtual-channel resource controls, advanced error reporting status/mask/severity, root error command/status, TLP prefix logs, secondary PCIe link controls, per-lane equalization controls for lanes 0-15, and ACS capability/control bits.
- `BIF_CFG_DEV1_RC1_*` root-complex PCI configuration fields. This family starts at vendor/device ID and covers command/status, class code, base address, bridge bus numbers and apertures, capability pointer, interrupt/bridge controls, power management capability/status, PCIe device/link/slot/root capability sets, MSI/SSID/MSI-map, vendor-specific capability data, virtual channel capability/resource controls, AER, link equalization, lane equalization, and ACS.
- `BIF_BX_PF0_MM_INDEX`, `BIF_BX_PF0_MM_DATA`, and `BIF_BX_PF0_MM_INDEX_HI`, which describe the PF0 MM indirect access aperture: low offset, high offset, aperture selection, and data payload.
- `BIF_BX_PF0_SYSHUB_INDEX_OVLP`, `BIF_BX_PF0_SYSHUB_DATA_OVLP`, `BIF_BX_PF0_PCIE_INDEX`, `BIF_BX_PF0_PCIE_DATA`, `BIF_BX_PF0_PCIE_INDEX2`, and `BIF_BX_PF0_PCIE_DATA2`, which expose overlapping system hub and PCIe indirect index/data windows.
- `BIF_BX_PF0_SBIOS_SCRATCH_*` and `BIF_BX_PF0_BIOS_SCRATCH_*`, full-width scratch registers used for firmware/driver handoff or diagnostic state.
- `BIF_BX_PF0_BIF_RLC_INTR_CNTL`, `BIF_BX_PF0_BIF_VCE_INTR_CNTL`, and `BIF_BX_PF0_BIF_UVD_INTR_CNTL`, which expose interrupt enable, status, clear, and force bits for RLC, VCE, and UVD BIF interrupt paths.
- `BIF_BX_PF0_GFX_MMIOREG_CAM_ADDR*`, `BIF_BX_PF0_GFX_MMIOREG_CAM_REMAP_ADDR*`, and CAM completion/control registers, which define graphics MMIO remap CAM address/mask/remap address fields and completion behavior.
- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0`, with reset, interrupt message number, MSI multi-message, ARI, atomics, OBFF, TPH, PASID, ATS, PRI, BAR aperture, DPA, PME, and LTR strap bits.
- `RCC_EP_DEV0_0_*` endpoint PCIe control/status fields for scratch, reset/control, interrupt control/status, RX control, bus/config control, LTR transmit behavior, DPA power allocation, PME, TX requester ID, error control, RX error-ignore controls, and link-speed strap bits.
- `RCC_DWN_DEV0_0_*` downstream PCIe controls for reserved/scratch registers, HWINIT write locking, UR reporting, LTR unsupported-request handling, extended tag override, FLR extension mode, PMI/CPL timeout behavior, and hidden config decode enables.
- `RCC_DWNP_DEV0_0_*` downstream-port PCIe controls for AER error reporting, RX error-ignore behavior, completion timeout disable, FLR timeout disable, link-speed straps, bandwidth-notification disable, multi-function strap, and LTR message information from endpoint.
- `BIF_BX_PF0_BIF_MM_INDACCESS_CNTL`, `BIF_BX_PF0_BUS_CNTL`, scratch registers, reset enable/control, MM config register control, and the first part of `BIF_BX_PF0_INTERRUPT_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor behavior is limited to defining constants as the header is included; the enclosing include guard and include order live outside this line range.

The implied use flow is:

1. A driver source includes `nbio_7_0_sh_mask.h` and the paired NBIO offset header.
2. Driver code selects a register offset/base index from the offset header.
3. Driver code uses the macros from this chunk to mask, set, clear, or decode named hardware register fields.
4. Hardware state changes occur only when external consumer code performs register reads or writes.

The chunk itself has no sequencing rules, no validation of legal field values, and no knowledge of reset defaults. Legal programming order for PCIe, AER, MSI, DPA, FLR, reset, interrupt, and indirect-access fields must come from hardware documentation and driver code outside this generated mask header.

## State Modeled

The state represented here is NBIO/PCIe hardware register state, not C program state. Important state categories visible in the macro names include:

- PCI root-complex configuration state for devices 0 and 1: command/status bits, class/revision identity, bridge aperture/bus-number configuration, interrupt pins/lines, bridge controls, power-management capability/status, PCIe device/link/slot/root capabilities and controls, MSI routing, subsystem IDs, and vendor-specific capability payloads.
- PCIe error-management state: AER uncorrectable and correctable error status/mask/severity fields, root error command/status, error source IDs, header logs, TLP prefix logs, error reporting disable controls, header-log timeout controls, poisoned TLP handling, and immediate error-message behavior.
- PCIe link and feature state: supported/target link speed, autonomous speed disable, compliance modes, de-emphasis and equalization state, link bandwidth notification controls, ACS controls, ARI/atomics/LTR/OBFF/TPH/PASID/ATS/PRI capability bits, and per-lane equalization settings.
- Indirect register access state: PF0 MM index/data, high-index, PCIe index/data windows, and system hub overlapping index/data windows.
- Firmware/diagnostic state: SBIOS and BIOS scratch registers.
- Interrupt state: BIF interrupt enable/status/clear/force bits for RLC/VCE/UVD blocks and the beginning of PF0 interrupt control fields for IH dummy reads, non-snoop requests, delay counter, generated IH interrupt enable, and MSI dummy-read bypass.
- Graphics MMIO remap state: CAM address, mask, remap address, CAM control, and completion response fields.
- Reset/FLR and virtualization-related state: reset enables, link training enable, multi-function strap, FLR extension/timeout controls, function requester IDs, BAR aperture straps, SR-IOV-oriented PF/VF decode windows, and BIF bus controls affecting endpoint/downstream/software-upstream behavior.
- Power-management and latency state: PMI/PME bits, LTR transmit/private message controls, DPA capability/latency/control fields, DPA substate power allocations, and D-state controls.

Because this is a generated mask file, none of these state values are stored here. The macros only define how external code should address individual bitfields.

## Dependencies

Primary local dependency is the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`, which should provide `reg*` register offsets and `_BASE_IDX` constants corresponding to the register names in this mask header. The offset file is needed because this chunk names fields but not register addresses.

Related NBIO generation products include `nbio_7_0_default.h` for default values and `nbio_7_0_smn.h` for SMN-addressed registers. The exact reset defaults, access width, and indirect-vs-direct access path are not represented in this chunk.

Observed same-family and neighboring generated headers in the tree include NBIO 2.3, 4.3.0, 6.1, 7.2.0, 7.4, 7.7.0, 7.9.0, and 7.11.0 variants. Similar macro names appear across those versions, but offsets and valid fields may differ by ASIC generation.

Repository search shows direct runtime consumers for related NBIO/RCC macros in AMDGPU NBIF code, for example `nbif_v6_3_1.c` uses `RCC_EP_DEV0_0_EP_PCIE_TX_LTR_CNTL__LTR_PRIV_MSG_DIS_IN_PM_NON_D0_MASK` and `RCC_EP_DEV0_0_EP_PCIE_TX_LTR_CNTL__LTR_PRIV_RST_LTR_IN_DL_DOWN_MASK` from the same register family. That is not a direct proof that this exact NBIO 7.0 chunk is used by the same file; it demonstrates the expected consumption pattern for these generated register masks.

## Risks

- These constants are part of a hardware ABI. A wrong bit shift or mask can silently program the wrong PCIe/NBIO field, causing link-training problems, interrupt loss, firmware handoff issues, broken reset/FLR behavior, incorrect AER reporting, bad MSI routing, or invalid bridge aperture programming.
- The range starts and ends on partial register definitions. `BIF_CFG_DEV0_RC1_SLOT_STATUS` is missing its `_SHIFT` definitions in this chunk, while `BIF_BX_PF0_INTERRUPT_CNTL` is missing its masks and any subsequent interrupt-control registers after line 34201.
- Device 0 and device 1 root-complex macro families are highly repetitive. Copying field names across `BIF_CFG_DEV0_RC1_*` and `BIF_CFG_DEV1_RC1_*` risks using the right bit layout with the wrong register address family.
- Many fields have similar PCIe names but different scopes: endpoint (`EP`), downstream (`DWN`), downstream port (`DWNP`), root complex (`RC1`), PF0, PF/VF decode, and SYS decode. Consumer code must match the access path and virtualization scope.
- Full-width masks such as `0xFFFFFFFFL` are common. Consumers should use unsigned-width-safe operations when composing shifted fields, especially around high bits such as bit 31.
- Some fields disable checks or reporting, including error reporting disable, ignore-error controls, completion timeout disable, LTR unsupported-request ignore, FLR timeout disable, and reset controls. Misuse can hide real hardware faults or break recovery sequencing.
- Register names include generated spellings such as `PRECEEDINGWR_*`; downstream code must use the generated identifiers exactly even when spelling differs from normal prose.
- Strap fields describe latched hardware configuration. Treating them like ordinary mutable controls may be incorrect unless the paired hardware documentation and driver sequencing explicitly allow writes.

## Unresolved Cross-Chunk References

- Lines before 31731 contain the beginning of `BIF_CFG_DEV0_RC1_SLOT_STATUS`, including its `_SHIFT` macros and earlier masks. They are needed to validate the full slot-status definition.
- The preceding chunk likely contains the address block marker for the `BIF_CFG_DEV0_RC1` root-complex decode region and earlier device 0 PCI config registers, including vendor/device ID, command/status, base/bridge aperture, power-management, and first-generation PCIe capability fields.
- Lines after 34201 contain the remainder of `BIF_BX_PF0_INTERRUPT_CNTL`, beginning with mask definitions for fields whose shifts are visible at the end of this chunk. They also contain the following PF0 BIF controls such as `BIF_BX_PF0_INTERRUPT_CNTL2`, clock-request pad control, and feature-control registers.
- The paired offset/default headers are required to know addresses, base indices, and reset values. This chunk alone cannot determine whether a field is direct MMIO, indirect MMIO, PCI config space, strap-only, read-only, write-one-to-clear, or otherwise access restricted.
- Runtime semantics for legal values, programming order, write side effects, and virtualization constraints are external to this generated mask header and must be resolved from AMDGPU NBIO driver code, generated register metadata, and hardware documentation.
