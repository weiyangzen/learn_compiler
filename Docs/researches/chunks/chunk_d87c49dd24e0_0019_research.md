# Chunk Research: chunk_d87c49dd24e0_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 44122-46554

## Scope

This chunk is a data-only slice of the generated AMD NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bit fields under `BIF_CFG_DEV0_EPF0_VF*` virtual-function blocks.

The range starts in the middle of `BIF_CFG_DEV0_EPF0_VF10_PCIE_UNCORR_ERR_MASK`, continues through the rest of the VF10 Advanced Error Reporting and ARI field definitions, contains complete VF11, VF12, and VF13 field-mask blocks, and ends in the middle of `BIF_CFG_DEV0_EPF0_VF14_DEVICE_CAP`. It has no functions, structs, enums, inline helpers, executable statements, or include directives.

Within the requested range there are 2,143 `#define` entries: 1,069 `__SHIFT` constants and 1,074 `_MASK` constants, covering 279 register names. The visible per-VF register groups are:

- VF10: the tail of AER uncorrectable-error mask/severity, correctable-error status/mask, AER capability/control, header logs, TLP prefix logs, and ARI capability/control.
- VF11, VF12, VF13: complete repeated PCI config-space field maps from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF14: the beginning of a repeated PCI config-space field map from `VENDOR_ID` through the first four visible `DEVICE_CAP` mask fields.

## APIs And Data Defined

The public API surface is a generated macro namespace. Each register field gets a shift macro and a mask macro named in this pattern:

`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`

The macros define bit positions and bitmasks for callers that read, write, or update PCIe configuration registers. They do not define register addresses; the companion offset header provides `cfgBIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>` offsets for the same logical registers.

Major visible register families include:

- Conventional PCI header fields: vendor/device IDs, command/status bits, revision and class-code bytes, cache-line and latency registers, header/BIST, BARs 1-6, CardBus CIS pointer, subsystem IDs, ROM BAR fields, capability pointer, interrupt line/pin, minimum grant, and maximum latency.
- PCIe base capability fields: capability list header, PCIe capability, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X fields: capability list entries, message-control bits, 32-bit and 64-bit address/data/mask/pending fields, MSI-X table and pending-bit-array fields.
- Vendor-specific enhanced capability fields: enhanced capability list header, vendor-specific header, and two vendor-specific payload dwords.
- Advanced Error Reporting fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- ARI fields: ARI enhanced capability list, ARI capability, and ARI control/function-group fields.

The VF11, VF12, and VF13 blocks are structurally identical in this range. The VF number embedded in the macro name is part of the API, so consumers can select the correct virtual function by token-pasting or explicit macro reference.

## Control Flow

There is no runtime control flow in this chunk. It participates in compile-time register access construction.

The typical consuming flow is:

1. AMDGPU NBIO or SMU code includes `nbio_4_3_0_sh_mask.h` with the matching NBIO offset header.
2. Code reads or prepares a PCIe config register value using the corresponding `cfgBIF_CFG_*` offset macro from the offset header.
3. A field value is extracted or inserted using the `__SHIFT` and `_MASK` macros from this header.
4. The final value is passed to low-level AMDGPU register/config-space access helpers.

Because this chunk defines only constants, it affects control flow indirectly. A wrong field mask or shift can make later driver decisions observe the wrong PCIe capability, enable the wrong feature bit, fail to mask an error source, or write an unintended control bit.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes by itself. Its constants describe hardware-visible state owned by NBIO/BIF PCIe configuration space.

State represented by the fields includes:

- PCI command/status enables and sticky status bits such as memory access, bus mastering, interrupt disable, SERR, parity reporting, target/master abort reporting, and capability-list presence.
- BAR and ROM BAR address/control fields, including ROM enable and ROM validation status/details.
- PCIe device and link state such as max payload, FLR support/initiation, relaxed ordering, no-snoop, read request size, link speed/width, ASPM, retrain/common-clock controls, data-link status, bandwidth notifications, and equalization/target speed controls.
- MSI/MSI-X capability state, including enable bits, vector counts, 64-bit/per-vector masking support, table/PBA BIR and offset fields, and message address/data/mask/pending fields.
- AER state and policy for uncorrectable and correctable PCIe errors, including DLP, surprise-down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned-TLP egress blocked bits.
- AER logging state for header log and TLP prefix log dwords.
- ARI capability/control state for MFVC/ACS function groups, next function number, and ARI function group selection.

Many masks are full-width register payload fields, such as BARs, message addresses, header logs, and TLP prefix logs using `0xFFFFFFFFL`. Narrow byte/word fields use `0xFFL`, `0xFFFFL`, or packed bit ranges.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes `nbio/nbio_4_3_0_sh_mask.h` for NBIO 4.3 register field definitions.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include the same header for SMU-side NBIO field access.
- The matching register-offset companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk only defines field positions and masks.
- Register access depends on AMDGPU low-level MMIO/config-space helpers and register macro conventions outside this chunk.
- The definitions correspond to PCI/PCIe architectural concepts, especially conventional PCI headers, PCIe capability structures, MSI/MSI-X, PCIe Advanced Error Reporting, vendor-specific extended capabilities, and ARI.

## Risks And Invariants

- Numeric fidelity is the main invariant. These masks and shifts are generated hardware contracts; a one-bit error can silently corrupt PCIe feature detection or control.
- Shift and mask pairs must stay consistent. For a field shifted by `n`, the matching mask must cover the correct bit or bit range at that position.
- The VF11, VF12, and VF13 blocks intentionally repeat the same register/field shape with only the VF index changed. A manual edit that changes one VF block but not its peers is suspicious unless backed by ASIC documentation.
- Some names contain repeated words such as `MASK__..._MASK` because the underlying register is itself a mask register. These are not duplicate suffix bugs.
- Full-width payload masks such as `0xFFFFFFFFL` are expected for BARs, message addresses, header logs, TLP prefix logs, and vendor-specific payload registers.
- AER status, mask, and severity fields reuse similar bit positions with different semantic suffixes. Confusing these groups can compile cleanly while changing whether software observes, masks, or classifies an error.
- This chunk starts and ends mid-register. Chunk-local validation must tolerate incomplete `VF10_PCIE_UNCORR_ERR_MASK` and `VF14_DEVICE_CAP` groups.

## Unresolved Cross-Chunk References

- Lines before 44122 contain the beginning of `BIF_CFG_DEV0_EPF0_VF10_PCIE_UNCORR_ERR_MASK` and earlier VF10 PCIe configuration fields, including the preceding uncorrectable-error status block.
- Lines after 46554 contain the remaining `BIF_CFG_DEV0_EPF0_VF14_DEVICE_CAP` masks and the rest of the VF14 PCIe configuration block.
- The offset values for the registers named here are outside this chunk in `nbio_4_3_0_offset.h`.
- The actual read/write call sites and any higher-level policy decisions using these fields are outside this generated header.
- The generator or source register database that produced the repeated VF blocks is not visible in this chunk, so any apparent omissions or ASIC-specific field choices should be verified against the generated source data rather than inferred from local repetition alone.
