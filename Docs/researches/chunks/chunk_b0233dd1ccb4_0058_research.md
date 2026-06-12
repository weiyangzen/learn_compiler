# Chunk Research: chunk_b0233dd1ccb4_0058

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 138579-141068

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.2.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or runtime initialization.

The visible range starts inside `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY`, continues through the end of the `BIF_CFG_DEV0_EPF3_1` PCIe capability/extended-capability field definitions, includes a complete `BIF_CFG_DEV0_EPF4_1` endpoint-function register-field block, and then includes the beginning of the `BIF_CFG_DEV0_EPF5_1` block through `MSI_MASK_64`. The range contains 2,120 visible `#define` lines, split into 1,053 `__SHIFT` macros and 1,067 `_MASK` macros across about 365 register/comment groups.

## APIs And Data Defined

The API surface is a generated macro namespace for extracting or composing NBIO PCI configuration register fields. Macro names have the shape:

- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>_MASK`

The chunk defines field positions and masks for three endpoint-function prefixes:

- `BIF_CFG_DEV0_EPF3_1`: starts mid advanced-error-reporting severity fields, then covers corrected-error status/mask, AER control/header/TLP-prefix logs, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, TPH requester capability/control, and all visible TPH steering-table entries 0-63.
- `BIF_CFG_DEV0_EPF4_1`: a complete endpoint-function block for standard PCI config fields and PCIe capabilities. It includes vendor/device ID, command/status, class/revision, BARs, ROM, capability pointers, interrupt fields, vendor capability, power management, PCIe device/link capabilities and controls, MSI/MSI-X, vendor-specific extended capability, AER, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, TPH requester, and TPH steering-table entries 0-63.
- `BIF_CFG_DEV0_EPF5_1`: the start of the next endpoint-function block, covering standard PCI config fields through PCIe device/link capability/control/status, second-generation device/link capability/control/status, and MSI fields through `MSI_MASK_64`.

Important field families visible in the chunk include:

- PCI command/status controls such as `IOEN_DN`, `MEMEN_DN`, `BUS_MASTER_EN`, parity/error status, capability-list support, and interrupt status.
- PCIe device/link controls such as payload size, read request size, relaxed ordering, no-snoop, FLR initiation, current/target link speed, negotiated width, retrain/link disable, ASPM/PM control, equalization status, DRS and crosslink-related fields.
- Interrupt delivery metadata for MSI/MSI-X: MSI enable and multiple-message fields, 64-bit capability, message address/data, mask and pending registers, MSI-X table/PBA BIR and offset fields.
- Advanced Error Reporting fields for uncorrectable/correctable status, masks, severity, first-error pointer, ECRC controls, header logs, and TLP-prefix logs.
- Extended capabilities for BAR sizing/control, power budget data, dynamic power allocation substates, access control services, PASID, ARI, and TPH requester steering tags.

## Control Flow

There is no direct control flow in this chunk. The macros are compile-time constants consumed by driver code and register-access helpers.

The typical consuming flow is:

1. A source file includes `nbio_7_2_0_offset.h` for register addresses and `nbio_7_2_0_sh_mask.h` for field layout.
2. Register helpers read or prepare a register value using the matching address macro.
3. Callers isolate a field with `value & <FIELD>_MASK`, shift by `<FIELD>__SHIFT`, or compose a field value by shifting then masking.
4. The resulting register value is passed to MMIO/indirect config-space access helpers.

This chunk influences runtime behavior indirectly. If a shift or mask is wrong, consumers may enable, disable, report, or clear the wrong PCIe/NBIO hardware field.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. The constants describe mutable hardware state owned by NBIO/PCIe configuration space.

Consumers may use these fields to observe or modify:

- Endpoint PCI command/status and class/header metadata.
- PCIe link state, training, speed, width, ASPM, equalization, DRS, and compliance controls.
- Device error enables/status and AER severity/mask/status reporting.
- MSI/MSI-X message address, data, masks, pending bits, table, and PBA location.
- BAR sizing/control and ROM/base-address-visible fields.
- Power management, power budgeting, DPA substate status/control/allocation.
- ACS, PASID, ARI, and TPH requester capabilities and control state.

The repeated EPF3/EPF4/EPF5 naming is part of the state model: the same logical register field appears under different endpoint-function instances, and callers must choose the prefix matching the hardware function they are accessing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this exact header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` is the matching address header. These shift/mask macros are not useful for register access without the corresponding offset macros.
- Common AMDGPU register helpers and macros outside this chunk provide the actual read/modify/write operations. This header only supplies numeric field metadata.
- Neighbor generated NBIO headers such as `nbio_7_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and other `nbio_*_sh_mask.h` files provide similar namespaces for related ASIC versions, but this file is the NBIO 7.2.0 contract.
- PCI/PCIe architectural semantics are external to the chunk: field names such as `MAX_PAYLOAD_SIZE`, `LTR_EN`, `ACS_CNTL`, `PASID_ENABLE`, `ARI_FORWARDING_EN`, and AER status bits rely on PCIe register definitions and AMD's generated register database.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single incorrect mask or shift can silently target the wrong hardware bit.
- Macro names are API, not comments. Token-pasting or direct references require the exact `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>_{__SHIFT,_MASK}` spelling.
- Width and suffix preservation matter. Many masks use 16-bit, 32-bit, or full-register values with an `L` suffix; formatting tools must not reinterpret or truncate constants.
- The visible range is not a standalone header. It begins after the include guard and starts mid-register at `EPF3_1_PCIE_UNCORR_ERR_SEVERITY`.
- The chunk ends mid-`BIF_CFG_DEV0_EPF5_1` endpoint-function block after `MSI_MASK_64`; subsequent MSI pending, MSI-X, vendor-specific, AER, and later extended-capability fields are outside this range.
- Repeated blocks are intentional. EPF4 largely mirrors EPF3 and EPF5 field shapes, but prefixes distinguish endpoint-function instances. Deduplicating these macros would break consumers.
- Some field names include potentially surprising generated spellings, for example `TPH_REQR_EXTND_TPH_REQR_SUPPORED`; generated spelling must be preserved because downstream code may reference it verbatim.
- Cross-register workflows are not encoded here. For example, using TPH steering-table entries safely depends on the TPH requester capability/control fields, and AER logs are meaningful only with corresponding AER status and capability fields.

## Unresolved Cross-Chunk References

- Lines before 138579 contain the beginning of `BIF_CFG_DEV0_EPF3_1_PCIE_UNCORR_ERR_SEVERITY` and earlier EPF3 standard/MSI/MSI-X/AER fields.
- Lines after 141068 contain the remainder of the `BIF_CFG_DEV0_EPF5_1` block, including at least MSI pending, MSI-X, vendor-specific, AER, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, and TPH fields.
- The matching register offsets in `nbio_7_2_0_offset.h` are outside this chunk, so absolute register addresses cannot be resolved from this report alone.
- The code paths that decide when to program EPF3/EPF4/EPF5 fields are outside this generated header.
- The generator or authoritative AMD register database is not visible here, so the source of truth for repeated blocks, reserved bits, and capability-list ordering remains external.
