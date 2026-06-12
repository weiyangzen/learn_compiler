# Chunk Research: chunk_20cc113c121f_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 12362-14818

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV1_EPF*_0_*` register names. The range starts at `BIF_CFG_DEV1_EPF0_0_DEVICE_STATUS2` after earlier EPF0 base PCIe capability fields, covers the rest of visible EPF0 capability and extended capability fields, covers the complete visible EPF1 function block, and covers EPF2 from `VENDOR_ID` through `PCIE_TLP_PREFIX_LOG0`.

The range is data-only generated header content. It has no structs, enums, functions, inline helpers, executable statements, include directives, or include-guard boundaries. Within the requested lines there are 2,132 `#define` lines, split evenly between 1,066 `__SHIFT` constants and 1,066 `_MASK` constants, plus 321 register/comment markers.

## APIs And Data Defined

- The public API surface is a set of macro pairs named like `BIF_CFG_DEV1_EPF1_0_COMMAND__BUS_MASTER_EN__SHIFT` and `BIF_CFG_DEV1_EPF1_0_COMMAND__BUS_MASTER_EN_MASK`.
- `__SHIFT` macros provide the bit position for a named field. `_MASK` macros provide the already-shifted field mask, usually with an `L` suffix.
- The macros are field definitions only. The matching register offsets are in `nbio_7_0_offset.h`, where this same register family uses `cfgBIF_CFG_DEV1_EPF*_0_*` names.
- EPF0 content in this range begins after its `DEVICE_CAP2` and `DEVICE_CNTL2` definitions and includes PCIe 2.0 status/control, MSI/MSI-X, SATA, vendor-specific, virtual-channel, advanced error reporting, BAR capability, power-budgeting, dynamic power allocation, secondary PCIe, ACS, LTR, and ARI fields.
- EPF1 content starts at `// addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp` and defines a full PCI function-style field set: vendor/device IDs, command/status, class/revision fields, BARs, adapter/ROM/capability pointers, interrupt/min/max latency fields, vendor and power-management capability fields, USB-related SBRN/FLADJ/DBESL fields, PCIe capability/device/link fields, MSI/MSI-X, SATA, vendor-specific fields, advanced error reporting, BAR capability, power-budgeting, DPA, ACS, and ARI.
- EPF2 content starts at `// addressBlock: nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` and repeats the same early PCI function and PCIe/AER pattern through `BIF_CFG_DEV1_EPF2_0_PCIE_TLP_PREFIX_LOG0`.
- Repeated field groups are intentionally regular across EPF0, EPF1, and EPF2. Examples include `COMMAND` access enables, `STATUS` error/signaling bits, `PMI_*` power-management fields, `DEVICE_CAP*` and `LINK_*` PCIe capability fields, MSI/MSI-X fields, AER uncorrectable/correctable status/mask/severity fields, header-log words, and TLP-prefix log words.

## Control Flow

There is no runtime control flow in this chunk. Consumers use the macros through token-pasting register helpers and MMIO/config-space access helpers.

The typical consuming flow is:

1. A NBIO 7.0 source file includes `nbio_7_0_offset.h` and this `nbio_7_0_sh_mask.h` header.
2. Code reads a register value through helpers such as `RREG32`, `RREG32_PCIE`, `RREG32_PCIE_EXT`, or SOC15 register-entry helpers, using an offset macro from the matching offset header.
3. Code extracts or updates a field through helper macros such as `REG_FIELD_MASK`, `REG_FIELD_SHIFT`, `REG_GET_FIELD`, `REG_SET_FIELD`, `SOC15_REG_FIELD`, or `SOC15_REG_FIELD_VAL`, which paste `reg##__##field##_MASK` and `reg##__##field##__SHIFT`.
4. The generated constants in this chunk determine which bits are preserved, cleared, set, interpreted as status, or interpreted as capability data.

This chunk therefore affects runtime behavior indirectly. Incorrect shift or mask data can change PCIe link negotiation handling, MSI/MSI-X programming, PCI power-management interpretation, AER reporting, BAR sizing/control, DPA allocation, ACS policy, ARI forwarding, and diagnostic error-log decoding.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants describe hardware register bit layout for PCIe endpoint functions on NBIO device 1, endpoint functions 0-2.
- Consumers may use the fields to read status state, such as link state, equalization phase status, MSI pending bits, AER uncorrectable/correctable status bits, power-budget data, DPA status, ACS capability, and ARI capability.
- Consumers may use the fields to write control state, such as command register enables, power-management control/status, PCIe device/link control, MSI/MSI-X enable and mask bits, AER masks/severity/ECRC controls, BAR control fields, DPA control and substate allocations, ACS control, and ARI control.
- Several registers expose full-width diagnostic words, for example AER header logs and TLP-prefix logs. Their mask/shift pairs intentionally cover all 32 bits.
- The EPF blocks are function-scoped state descriptions. A token or prefix mix-up between `EPF0`, `EPF1`, and `EPF2` would still compile in many cases but would describe or manipulate a different endpoint function's register layout.

## Dependencies

- Direct includers of this header visible in the AMD DRM tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; it supplies `cfgBIF_CFG_DEV1_EPF*_0_*` offsets for the register names whose fields are defined here.
- Field access depends on common AMDGPU macros in `amdgpu.h`, including `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- SOC15-style register table code can consume masks/shifts through `SOC15_REG_FIELD` and related macros in `soc15.h`.
- PCIe register access depends on AMDGPU accessors such as `amdgpu_reg_pcie_rd32`, `amdgpu_reg_pcie_wr32`, `amdgpu_reg_pciep_rd32`, `amdgpu_reg_pciep_wr32`, `amdgpu_reg_pcie_ext_rd32`, and `amdgpu_reg_pcie_ext_wr32`, selected by the wrapper macro used by the caller.
- Closely related generated NBIO headers such as `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h` define similar register families with ASIC-specific field differences; they are useful for comparison but are not interchangeable contracts.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Any manual change to a shift or mask can silently corrupt a bitfield extraction or update.
- Each field requires a consistent pair: `REG__FIELD__SHIFT` must match `REG__FIELD_MASK`. A mismatched pair will compile but extract, clear, or set the wrong bit range.
- Token-pasting consumers require exact spelling. Renaming fields, changing the double-underscore convention, or changing EPF prefixes breaks macro expansion or changes the target register family.
- The repeated EPF0/EPF1/EPF2 layouts are easy to copy incorrectly. A field that is valid for one EPF block may not be present at the same line-range boundary for another block, especially because this chunk starts in the middle of EPF0 and ends in the middle of EPF2.
- Some fields are reserved by design, for example `DEVICE_STATUS2__RESERVED` and NBIO 7.0 `LINK_CAP2__RESERVED`. Later ASIC headers split those reserved ranges into named PCIe features, so blindly porting definitions between NBIO versions is risky.
- AER status, mask, and severity registers use similarly named fields with different semantic suffixes. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` definitions could invert error reporting behavior or severity classification.
- Write-one-to-clear or hardware-owned status semantics are not encoded in this header. A field mask being present does not imply ordinary read/modify/write behavior is safe.
- The chunk is not a syntactically meaningful standalone header section. It lacks the file's opening guard and closing `#endif`, and it cuts through generated register blocks at both ends.

## Unresolved Cross-Chunk References

- The beginning of EPF0 is before this range. Earlier EPF0 definitions include `VENDOR_ID` through the start of `DEVICE_CAP2`/`DEVICE_CNTL2`, so this chunk cannot fully describe EPF0 by itself.
- EPF2 continues after line 14818 with `PCIE_TLP_PREFIX_LOG1`, `PCIE_TLP_PREFIX_LOG2`, `PCIE_TLP_PREFIX_LOG3`, BAR capability/control fields, power-budgeting, DPA, ACS, and ARI fields.
- Later endpoint functions or other NBIO address blocks may appear after this range; this chunk only proves visible EPF0-EPF2 content.
- The matching numeric register offsets and address-space selection are outside this chunk in `nbio_7_0_offset.h`.
- The actual runtime call sites that read or write these specific EPF fields are outside the requested range; this header only exposes the bit layout.
- The generator or authoritative register database for NBIO 7.0 is not visible here, so reserved-field intent, hardware access type, reset values, and side effects cannot be verified from this chunk alone.
